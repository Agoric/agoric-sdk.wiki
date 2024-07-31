Within a vat, calls to `console` go to the console device and thus appear in the slog. They also go to STDOUT and STDERR. We anticipate a more comprehensive logging solution (see https://github.com/Agoric/agoric-sdk/issues/1318 ) eventually.

Meanwhile, we have some conventions for log messages that aid debugging and operations.

'⚠️' and '🚨' are used through application code to signal [warnings](https://github.com/search?q=repo%3AAgoric%2Fagoric-sdk%20%F0%9F%9A%A8&type=code) and [errors](https://github.com/search?q=repo%3AAgoric%2Fagoric-sdk+%E2%9A%A0%EF%B8%8F&type=code).

🚨 indicates something that should never happen. A log line with 🚨 is a critical error and alerts OpCo accordingly.
 
⚠️ indicates something that is not expected but was recovered from.  A log line with ⚠️ is a warning and alerts OpCo accordingly.
