
* Cosmos-SDK -based application starts from [app.go](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/app.go)
* app knows about swingset due to inclusion of `swingset.NewAppModule` at [line 201](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/app.go#L201)
* cosmos transaction arrives, containing a message for swingset
* block proposer processes txn from mempool, or validator processes txn from proposed block
* swingset message is parsed/routed to swingset handler [x/swingset/handler.go: NewHandler](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/x/swingset/handler.go#L47)
* message goes to [`handleMsgDeliverInbound()`](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/x/swingset/handler.go#L96)
* message is wrapped in a `DELIVER_INBOUND` JSON structure, stringified, sent to `CallToNode` at [handler.go#L123](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/x/swingset/handler.go#L123)
* `CallToNode` passes to [`NodeMessageSender`](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/x/swingset/handler.go#L42), which is registered at startup time ([lib/daemon/main.go line 67](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/lib/daemon/main.go#L67)) to point at `sendToNode`
* `sendToNode` ([lib/agcosmosdaemon.go line 34](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/lib/agcosmosdaemon.go#L34)) is a Go function that [calls](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/lib/agcosmosdaemon.go#L43) a C function `toNode`, which is [passed into](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/lib/agcosmosdaemon.go#L32) `RunAG_COSMOS` by `runAG_COSMOS` ([lib/agcosmosdaemon-node.cc line 144](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/lib/agcosmosdaemon-node.cc#L144)) where it comes from `SendToNode`
* `SendToNode` is defined in [agcosmosdaemon-node.cc line 73](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/lib/agcosmosdaemon-node.cc#L73)
* ... additional magic happens ...
* something appears in javascript in `toSwingSet` ([lib/ag-chain-cosmos line 80](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/lib/ag-chain-cosmos#L80))
* that calls `toSwingSet0` wrapped in some error-reporting `then()`s
* [`toSwingSet0`](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/lib/ag-chain-cosmos#L132) starts swingset, if necessary, then calls `deliverInbound()`
  * that's for messages in transactions
  * `BeginBlock` follows a similar pathway and langes on `deliverStartBlock()`
* [`deliverInbound()`] dispatches into [`lib/launch-chain` line 113](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/lib/launch-chain.js#L113)
* that calls a method on the Mailbox device (`md.deliverInbound`) which might add a delivery to the kernel run-queue
* if so:
  * it calls [`turnCrank()`](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/lib/launch-chain.js#L85), which uses `controller.run()` to cycle the kernel run-queue to completion
  * then it copies any outgoing messages into `mailboxStorage`, which routes back into Go
    * that lands in [x/swingset/storage.go `storageHandler.Receive` line 58](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/x/swingset/storage.go#L58)
    * that goes to the Keeper in [x/swingset/internal/keeper.go](https://github.com/Agoric/agoric-sdk/blob/cosmic-swingset-v0.11.4/packages/cosmic-swingset/x/swingset/internal/keeper.go)
    * that adds it to the Cosmos-SDK application state, where it gets hashed into the next block, and can be queried by clients like `ag-cosmos-helper`
