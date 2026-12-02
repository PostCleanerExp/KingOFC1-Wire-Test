# King Wire duration experiment

Branch: `king-wire-duration-poc-20261202`

This prototype carries the requested duration (1, 7, 15, 30 days, or lifetime) from Time Lag Keys to the configured King Wire GitHub Pages Steps and Destination documents.

## Safety / compatibility boundary

- The original IP + current-day key-generation formula in `index.html` is unchanged.
- The Android APK's protected/native key verifier is not modified.
- The selected duration is shown in the pages as a requested/experimental option. It is **not proof** that the app will accept the key for longer than 24 hours.
- The server-side Time Lag Keys key-box access session remains 30 seconds. That timer only controls the temporary iframe window and is not the license validity period.
- Public visitors are restricted server-side to `1` (1 Day). The extra choices are only accepted when a valid Zero Panel admin session is present.
- Other tools do not receive duration query parameters.

To make 7/15/30-day and Lifetime validity real, the Android verifier must be updated to validate an issued-at/expiry or lifetime field (ideally with a signed server token), then tested against the APK. Blindly editing the protected native library is intentionally out of scope.
