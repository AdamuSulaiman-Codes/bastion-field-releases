# Bastion Field — Android Test Build

[**Download Bastion Field v1.0.1 APK**](https://github.com/AdamuSulaiman-Codes/bastion-field-releases/releases/download/v1.0.1-field-test/BastionField-v1.0.1-field-test.apk)

- Android 7.0+
- Allow “Install unknown apps” when prompted
- SHA-256: `fc87f7b45eb87bbaea886b6bee6495194c0d8ee2caf2dc7b014818163ff42304`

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
2. Open **Patrols** and select **Spectra Tech Office**. It has 4 checkpoints (`A`–`D`) and a route.
3. To assign specific guards, open **Patrols → Routes → Edit / assign guards**.
   - Example: Guard A gets `A + C`; Guard B gets `B + D`.
   - Leave assigned guards empty only for a route every site guard should see.
   - Guards with no assigned route and no shared route get no patrol checkpoints.
4. On the phone, sign in with **055 / 377991** and workspace **GRD-QJK5-AC2K**.
5. Open **Profile → Face setup** and enroll the tester’s face.
6. Allow camera and location permissions.
7. Open **Patrol**. The trail records automatically.
8. Walk to Point `A` and tap **Take Attendance**.
9. Complete the face scan at the point. Face + GPS must both pass.
10. Repeat for `B`, `C`, and `D`.
11. On Desktop, open **Patrols → Spectra Tech Office → today**.
12. Use **Full map**, **Trails**, **Route line**, and **Distances** to inspect the walk.

Checkpoints use a 30 m radius with a small GPS tolerance. Space points at least ~60 m apart where possible. Outside that radius, check-in is rejected.

The APK connects through the current test tunnel. Keep the backend and ngrok running during the test. If the tunnel URL changes, a new APK build is required.
