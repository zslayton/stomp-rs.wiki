## v0.1.1
* Includes [a small fix](https://github.com/zslayton/stomp-rs/commit/8c491750816f545a4a43f21fc461b2c1a80e2d58) to keep up with a change made to the CharEq trait upstream.

## v0.1.0
The first release of `stomp-rs`. Includes a nearly full implementation of STOMP 1.2.

* Cargo compatibility
* Rust CI integration
* Connecting (with or without credentials)
* Subscribing with callbacks
* Unsubscribe
* Receiving message frames
* Sending text
* Sending bytes
* Auto/Client/ClientIndividual acknowledgement modes
* Transactions
* Receipts for SEND frames
* ERROR frame handling
* Listen loop
* Disconnecting
