# Security policy

## Supported versions

Security fixes target the latest release and the `main` branch.

## Reporting a vulnerability

**Do not post vulnerability details in a public issue.**

In the repository's **Security** tab, select **Report a vulnerability** to file a private report on GitHub.

If private reporting is unavailable, ask [@rizariaputrawira](https://github.com/rizariaputrawira) for a private reporting channel without sharing vulnerability details.

Please include:

- Affected files or features
- Steps to reproduce
- Expected and actual behavior
- Operating system and browser, including the browser version
- Files needed to reproduce the issue or a proof of concept, if safe to share

Do not publicly post exploit details for issues that could affect users.

## Security notes

- The app is designed to run locally.
- The local server (`scripts/run_local_server.py`) listens only on `127.0.0.1`. Other computers cannot connect to it.
- The OBS helper APIs (`/api/obs/*`) are intended for `127.0.0.1` or `localhost` and accept only trusted local Host, Origin, and Referer values.
- The local server does not send CORS allow headers for the OBS helper APIs.
- OBS snapshots may contain avatar images, item images, and settings. Treat them as user data.
- Regression tests cover the OBS helper APIs' DNS rebinding protections.
- The local server sends CSP and Permissions-Policy headers.
- The browser processes camera and microphone data.
- The app loads MediaPipe face tracking assets from `vendor/mediapipe/` at runtime, without an external CDN.
