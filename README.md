# SmarTodo build dependency mirrors

Binary mirrors for SmarTodo build dependencies whose upstream download hosts are
temporarily unavailable.

## onnxruntime-c

`onnxruntime-c` 1.24.3 is published on CocoaPods trunk, but its `source` URL
(`https://download.onnxruntime.ai/pod-archive-onnxruntime-c-1.24.3.zip`) started
returning a certificate for `*.azureedge.net` and then HTTP 404 in November 2026,
which breaks `pod install` on iOS/macOS.

The archive in the `onnxruntime-c-1.24.3` release is a repack of the exact
`onnxruntime.xcframework`, `Headers` and `LICENSE` that CocoaPods had downloaded
from the official URL before the outage.

- SHA-256: `17e6ce4d6f8f4b11fcbcb05f8a4fe97f65dc9006e4fcf96bec5f4e9b502e5015`

Remove this mirror once Microsoft restores the official download.
