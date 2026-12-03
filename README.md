# Bastion Field — Android Test Build

[**Download Bastion Field v1.0.3 APK (64-bit ARM)**](https://github.com/AdamuSulaiman-Codes/bastion-field-releases/releases/download/v1.0.3-field-test/BastionField-v1.0.3-field-test.apk)

- Android 7.0+
- Allow “Install unknown apps” when prompted
- SHA-256: `153336bebe3fb8dd1f9d64e35a796e3bebe7a51f2fefdeaaad76a539a8843676`

## Test access

```text
Desktop admin
demo@bastionos.dev
BastionDemo!2026

Mobile guard
Officer:  Baba Hans
Guard ID: 055
PIN:      377991
Workspace code: GRD-QJK5-AC2K
Assigned site:  Spectra Tech Office
```

## Patrol test

1. Sign in to Desktop with the admin account.
2. Open **Patrols** and select **Spectra Tech Office**.
3. Create or edit a route. Set its **checkpoints**, **patrol days**, and **time window**.
4. Optionally assign specific guards. Empty means the route is shared with every guard on the site.
5. On the phone, sign in with **055 / 377991** and workspace **GRD-QJK5-AC2K**.
6. Open **Profile → Face setup** and enroll the tester’s face.
7. Allow camera and location permissions. Choose **Allow all the time** for background tracking.
8. Open **Patrol**. The trail records automatically and continues in the background. In the face scanner, tap **Light** for night use.
9. Verify points in route order. Face + GPS must both pass.
10. On Desktop, open **Patrols → Spectra Tech Office → today**.
11. Use **Full map**, **Trails**, **Route line**, and **Distances**.
12. Clear a single guard’s trail from the movement panel, or clear the whole day from the toolbar.

Checkpoints use a 30 m radius. Outside the radius, outside the route day/time window, or out of order is rejected by the server.

The APK connects through the current test tunnel. Keep the backend and ngrok running during the test. If the tunnel URL changes, a new APK build is required.
