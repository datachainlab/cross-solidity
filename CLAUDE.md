# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Solidity implementation of [Cross Framework](https://github.com/datachainlab/cross) (cross-chain atomic transactions) on top of [yui-ibc-solidity](https://github.com/hyperledger-labs/yui-ibc-solidity). Only the simple-commit protocol has a coordinator; `COMMIT_PROTOCOL_TPC` reverts with `TPCNotImplemented`.

## Commands

Solidity dependencies (yui-ibc-solidity, OpenZeppelin, forge-std) come from npm, not git submodules, so nothing compiles before `npm ci`. Its `postinstall` also runs husky and `forge build`. CI uses Node 26 and Go 1.24. npm must be 11.13.0 or later: the npm bundled with Node 25 rejects our git dependencies under `allow-git=root` in `.npmrc`.

```sh
npm ci
npm run compile          # forge build (via_ir, solc 0.8.30, evm london)
npm test                 # forge test -vvv
npm run lint:sol         # solhint over src, test and script; warnings fail (--max-warnings 0)
npm run fmt:sol          # forge fmt (also run on commit via lint-staged)
npm run coverage:sol     # CI requires 96% line coverage, excluding proto and abstract base files
npm run snapshot         # regenerate .gas-snapshot
npm run snapshot:diff
make slither             # requires pip3 install slither-analyzer

# Single test / contract / file
forge test --match-test test_name -vvv
forge test --match-contract TxManagerTest -vvv
forge test --match-path test/TxManager.t.sol -vvv
```

### Go integration tests

`pkg/testing` runs against a live anvil at `127.0.0.1:8545` with the contracts deployed; it is separate from the forge tests.

```sh
NO_GEN_CODE=1 ./script/setup.sh development   # start anvil (docker), deploy, regenerate pkg/consts/contract.go
make test                                     # go test -v ./pkg/...
go test -v ./pkg/testing -run 'TestChainTestSuite/TestInitiateTx'
./script/setup.sh down
```

Deployment (`script/DeployAll.s.sol`) reads its config from `deployments.toml` and writes the deployed addresses back to it. `script/confgen.js` then renders those addresses into `pkg/consts/contract.go`.

### Generated code

- `src/proto/**` is generated from `proto/**` with a pinned version of solidity-protobuf (see README): `SOLPB_DIR=... make protogen`. Do not hand-edit.
- `pkg/contract/**` holds abigen bindings. After changing the external ABI (including events and errors) of `CrossSimpleModule`, run `make abi SOURCE=CrossSimpleModule` (needs `jq` and `abigen`).
- Without `NO_GEN_CODE=1`, `setup.sh development` regenerates both of these.

## Architecture

### One storage, three contracts

`CrossSimpleModule` (a concrete `CrossModule`) is the only entry point and the only holder of state. `TxAuthManager` and `TxManager` are separately deployed logic contracts that it runs via `delegatecall`.

- `CrossModule` inherits the external API mixins `Initiator` (`initiateTx`), `Authenticator` (`signTx`, `extSignTx`) and `Coordinator` (`executeTx`, `coordinatorState`), plus the IBC callbacks, which are gated by `IBC_ROLE`.
- The mixins call only the abstract internal functions declared in `TxAuthManagerBase`, `TxManagerBase` and `PacketHandler`. `DelegatedLogicHandler` implements those by delegatecalling `ITxAuthManager` / `ITxManager`; the logic contracts implement the same bases with the real behaviour. Adding an operation therefore touches the base, the interface, the logic contract, `DelegatedLogicHandler`, and the mocks in the tests.
- `view` functions cannot delegatecall, so reads go through `_staticCallSelf` to an `onlySelf` external `__xxx` function that does. Inside these, `msg.sender` is the module itself, so never use it for access control there.

Storage rules that follow from the delegatecall design:

- All shared state lives in the ERC-7201 namespaced structs in `CrossStore` (auth, tx, coord). Do not add ordinary state variables to the logic contracts: they would alias `CrossSimpleModule`'s slots. The one exception is `TxManager`'s OpenZeppelin `ReentrancyGuard`, kept deliberately to rely on an audited implementation: it writes to slot 0, which is safe only because that is the unused base slot of `AccessControl`'s `_roles` mapping. Recheck this when changing the inheritance order or upgrading OpenZeppelin.
- Both logic contracts use `initializer`, and they share one `Initializable` slot in the module. Initializing both works only because it happens inside the `CrossModule` constructor.
- `CoordStateCompact` packs the coordinator state for exactly two participants using bitmasks; multi-party 2PC would need a redesign.

### Transaction lifecycle (simple commit)

1. `initiateTx` checks the chain ID and timeouts, computes the txID, validates the top-level signers (at most one `LOCAL` signer, which must equal `msg.sender`, plus any number of `EXTENSION` signers checked by verifiers), and records the tx as pending. The required accounts are the union of all `contract_transactions[].signers`. It never executes the tx, even when auth is already complete.
2. `signTx` (local, `msg.sender`) and `extSignTx` (extension) clear the remaining required accounts.
3. `executeTx` must be given the full original message again, because only its txID and the coordinator signers are stored. It calls `TxAtomicSimple._runSimpleProtocol`, which requires exactly two contract transactions: index 0 is the coordinator's own chain (empty port and channel), index 1 the counterparty. It calls `onContractPrepare` locally and sends a `PacketDataCall` over IBC. If prepare reverts, the tx is recorded as aborted and no packet is sent.
4. The participant's `onRecvPacket` calls `onContractCommitImmediately`. A revert there is caught and returned as a `COMMIT_STATUS_FAILED` acknowledgement.
5. The coordinator's `onAcknowledgementPacket` calls `onCommit` or `onAbort` on its module. These must not revert. Packet timeouts are not supported (`_handleTimeout` reverts).

The txID (`TxIDUtils`) is the sha256 of the protobuf-encoded `MsgInitiateTx` with the top-level `signers` emptied, since they may embed signatures over the txID.

### Extension points

- Contract modules implement `IContractModule`. Prefer extending `ContractModuleBase`, which forces an `_authorize` check before prepare and immediate commit. `src/example/ERC20TransferModule.sol` is the lock/commit/refund reference; its subclasses must verify in `_authorize` that `from` is an authenticated signer. `SimpleContractRegistry` supports a single module per deployment.
- Extension auth: an `IAuthExtensionVerifier` is registered per `auth_type.option.type_url` in the constructor. Extension accounts are identified by id, mode and type URL, ignoring `option.value` (the signature). Verifiers must bind the signature to the `txIDHash` they are given, or it can be replayed for another transaction; `SampleExtensionVerifier` does this by requiring the signed message to equal it.

Custom errors are shared through `ICrossError` and events through `ICrossEvent`.

### Tests

Each `test/X.t.sol` tests one layer in isolation, through an `XHarness` that exposes internals or combines the abstract contract with mock `TxManagerBase` / `TxAuthManagerBase` implementations.
