# Bastion Field — Android Test Build

[**Download Bastion Field v1.0.0 APK**](https://github.com/AdamuSulaiman-Codes/bastion-field-releases/releases/download/v1.0.0-field-test/BastionField-v1.0.0-field-test.apk)

- Android 7.0+
- Allow “Install unknown apps” when prompted
- SHA-256: `2a5c43a19805e6cfabbc33cba1e3ee0a426e5d4728f5961bf66df55ee4b8d2de`

## Test access

```text
Desktop admin
Email:    demo@bastionos.dev
Password: BastionDemo!2026

Mobile guard
Guard ID: T01
PIN:      392404
```

## Patrol test

1. Sign in to Desktop with the admin account.
2. Create a **Site** at the tester’s real location using the map/coordinate picker.
3. Open the site’s **Checkpoints** and add 4 points (`A`–`D`).
4. Create a **Patrol route** using those checkpoints.
5. Create/assign a guard to the site. Note the guard ID and PIN.
6. On the phone, sign in with that guard ID and PIN.
7. Open **Profile → Face setup** and enroll the tester’s face.
8. Allow camera and location permissions.
9. Open **Patrol**, walk to Point `A`, and tap **Take Attendance**.
10. Complete the face scan at the checkpoint. Face + GPS must both pass.
11. Repeat for `B`, `C`, and `D`.
12. On Desktop, open **Patrols**, select the site and today’s date. Route line, coverage, and timestamps should appear.

The APK connects through the current test tunnel. Keep the backend and ngrok running during the test. If the tunnel URL changes, a new APK build is required.

The preloaded **Field Test Site** has four clean checkpoints (`A`–`D`). `T01` is assigned there. If a different tester uses `T01`, re-enroll their face first.
