# Background lifecycle

The [host lifecycle guide](https://hub.evenrealities.com/docs/build/background-lifecycle) covers the plugin WebView. Behaviour depends on the platform, host version and loading mode. Test both resuming an existing session and launching a new WebView.

| Resource | What can happen | Recovery |
|---|---|---|
| JavaScript and timers | iOS can suspend execution. Android may reclaim the host process. | Save each important change. Restore state and schedule pending work once. |
| Storage | Browser storage belongs to an origin. URLs, resets or cleared data can change what is available. | Validate reads, check writes and await host-backed storage operations. See [device APIs](device-apis.md#storage). |
| Network | Requests may stall and sockets may disconnect. | Check health on resume, reconnect and avoid duplicate side effects. |
| Microphone and location | Capture or subscriptions may stop. | Restore only resources still needed. Use the same audio source and the last known location while waiting. |
| Display and input | An overlay, reconnect or cold start can change what a user sees. | Check device status, rebuild visible state and discard inputs from expired decisions. |

SDK 0.0.16 fixes duplicate timer callbacks. It requires Even App 2.2.10 or later. A timer alone cannot guarantee background execution. Persist state without relying on an exit callback. Dashboard [widgets](https://hub.evenrealities.com/docs/build/widgets) and [notifications](https://hub.evenrealities.com/docs/build/notifications) have separate host-managed lifecycles.

## Testing it

Use the [beta procedure](https://hub.evenrealities.com/docs/test/beta-testing) for the locked-phone check. QR preview is useful for device input and transfer timing. It cannot establish background reliability.

1. Install the intended beta. Launch from the glasses with the phone locked and the Even app in the background. Complete the primary task using the glasses or ring alone.
2. Leave the app idle for two minutes and verify the next gesture has a visible result. Lock for five minutes and relaunch. Check saved state, timers, subscriptions and connection health.
3. Unlock, switch to another phone app, then lock again. Test an Android cold start and an iOS resume. Check that setup is retained.
4. Double-tap on the root screen, cancel once, then confirm. Verify the WebView closes and Conversate opens without a restart.

Record host version, device, build and actual outcome for each run. See [submission](submission.md).
