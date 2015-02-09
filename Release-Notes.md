## v0.8.0
* Created a `ToFrameBody` trait to reduce noise at the `Session::message` callsite.
* Removed the `Session::send_text` and `Session::send_bytes` methods as well as their counterparts in Transaction
* `mime_type` is no longer a required parameter for `Session::message`. A `ContentType` can now be specified as an `OptionSetter` if desired.
* Exposed the `MessageBuilder` API from `Transaction`.

## v0.7.0
* Created `FrameHandler` trait to make error and receipt handling more ergonomic. Closures and custom structs are now supported.
* A per-message `ReceiptHandler` mechanism was added, allowing the developer to react statefully to the server's confirmation that a message was processed.
* SUBSCRIBE frames can now request a receipt by specifying a `ReceiptHandler` via the `SubscriptionBuilder`.

## v0.6.0
* Builder APIs for Sessions, Subscriptions and Messages. Allows for setting:
  * Custom headers
  * Suppressed headers
  * Heartbeat parameters
  * Credentials
  * Ack mode
* Tracking upstream change to the `parse` method's return value

## v0.5.2
* Rearranged example code following [this upstream change](https://github.com/rust-lang/rust/pull/21657).
* Simplified implementations of `MessageHandler` and `ToMessageHandler`
* Added groundwork for builder APIs
* Added `examples` directory
* `Transaction::abort` and `Transaction::commit` now consume `self`

## v0.5.1
Minor cleanup, tracking upstream changes.
* Added header_list! macro variant to simplify encoding Headers. Invoked as `header_list![ "key1" => "value1", "key2" => "value2", ... ]`
* Modified `Session::send` and `Session::receive` to return an `IoResult`.
* `std::io` renamed to `std::old_io` as Rust developers refactor `std::io`.
* `#[allow(unstable)]` dropped in favor of per-feature allow statements



## v0.5.0
* Introduced the `ToMessageHandler` trait, allowing the `Session::subscribe` method to take any of the following as its callback:
  * `Fn(&Frame) -> AckOrNack`
  * `FnMut(&Frame) -> AckOrNack`
  * `Sender<Frame>`
  * Custom implementation

## v0.4.0
* The subscription::MessageHandler trait replaced bare functions (fn) in subscriptions to allow state to be tracked across invocations.
* @fribeiro1 added a convenience macro for creating a set of Headers (header_list!)
* Updates to now-deprecated method calls

## v0.3.7
Tracking upstream changes:
* `isize`/`usize`
* Threads are already detached by default following spawn()
* macro_use pragma required for logging crate

## v0.3.6
Tracked upstream changes:
* `from_str` replaced with `parse`
* `from_utf8` returns a `Result` instead of an `Option`
* `std::slice::Items` became `collections::Iter`
* `deriving` renamed to `derive`

## v0.3.5
This release was published to `crates.io`, but upon updating `rustc` it was found that it was already obsolete. Its changes are included in 0.3.6.

## v0.3.4
* `proc` purged
* `Copy` opted in

## v0.3.3
Minor updates to Cargo.toml in order to [publish](https://crates.io/crates/stomp) to crates.io.

## v0.3.2
Tracking changes to Rust master:
* Enums namespaced
* Old *_with(...) methods supplanted by BorrowFrom based methods.

## v0.3.1
Small changes to catch up after a number of breaking changes landed in the language.
* Rename fail! to panic!
* Update usage of &str with HashMap's find_equiv and pop_equiv
* Constants made uppercase
* Fixed renamed imports

## v0.3.0
* Heartbeat
* Multithreaded Architecture
* Writes are now buffered

# v0.2.0
* Callbacks now take a `&Frame` instead of a `Frame` to reduce allocations needed for bookkeeping.
* Fixed a copy/paste error that prevented `Transaction::abort` from working properly.
* Replaced calls to deprecated `String::append` and `Vec::as_slice` methods.
* General code cleanup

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
