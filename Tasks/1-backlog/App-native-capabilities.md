# App-native-capabilities — phase 1b native capabilities (later wave)

- **ID:** T-0026
- **Depends on:** `App-native-interop-spike` verdict

Not scheduled. Each item becomes a task in `2-todo/` (via `task-planner`) after the spike. Plugin first, own `ffigen`/`jnigen` binding second, MethodChannel last; every one behind a core interface with a web fallback.

| Item | Why | Tier (first guess) |
|---|---|---|
| Secure token storage (Keychain / Keystore) | Needed with accounts and OTP (phase 1b) | T3 |
| Push notification permission prompt and registration | Design gap in the requirements; phase 2 channel | T2 |
| Real call / Telegram / Maps links in Help and trip details | Help sheet currently only shows the link and a Copy button | T1 |
| Share the e-ticket / trip reference | Native share sheet | T1 |
| Biometric unlock for My Trips | After accounts exist | T3 |
| Add trip to calendar | Only if the owner wants it | T2 |
