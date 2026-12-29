# dory for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for dory v0.45.1,
packaged unmodified from the official upstream Docker image.
Official site: https://getdory.dev/
Help / documentation: https://github.com/dorylab/dory
Source repository: https://github.com/fe2131-art/tos-dory
Publisher: fe2131-art

## Package contents

The submitted package (`dory-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `dory-fe2131art.lang`, `dory-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-dory#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-dory (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the App Center is disabled (DORY_APPS_ENABLED=false), so no catalog is fetched and no remote apps are installed. AI features are off (no DORY_AI_API_KEY), PostHog and Langfuse are off, and no Better Auth cloud, Stripe or mail keys are set, so the server contacts no AI, analytics or mail service. The Vercel Analytics script returns 404 in self-hosted mode (confirmed in the boot check), so no beacon leaves the NAS. Guest sign-in is available and email sign-up works without a mail server (verification off); no mail is sent, and invitations and password resets are not usable (their links point at localhost). Database credentials you enter are encrypted with a device-generated key stored in /data/.dory-secrets/ (mode 600). BETTER_AUTH_URL is set to http://localhost:3000 to pin the base URL; session cookies are not Secure-flagged over plain HTTP on the LAN, and TRUSTED_ORIGINS admits private-LAN origins only. First-boot secrets are random; deleting /data/.dory-secrets/ invalidates sessions and makes stored connection passwords undecryptable. If /data or /app/localdata is not writable the app runs from /tmp/dory-live/ and data does not survive container recreation (logged as WARNING). The demo sign-in is unavailable in docker mode, so there are no fixed demo credentials. It runs as a non-root user (1000:1000). Plain HTTP, trusted LAN only.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the App Center is disabled (DORY_APPS_ENABLED=false), so no catalog is fetched and no remote apps are installed. AI features are off (no DORY_AI_API_KEY), PostHog and Langfuse are off, and no Better Auth cloud, Stripe or mail keys are set, so the server contacts no AI, analytics or mail service. The Vercel Analytics script returns 404 in self-hosted mode (confirmed in the boot check), so no beacon leaves the NAS. Guest sign-in is available and email sign-up works without a mail server (verification off); no mail is sent, and invitations and password resets are not usable (their links point at localhost). Database credentials you enter are encrypted with a device-generated key stored in /data/.dory-secrets/ (mode 600). BETTER_AUTH_URL is set to http://localhost:3000 to pin the base URL; session cookies are not Secure-flagged over plain HTTP on the LAN, and TRUSTED_ORIGINS admits private-LAN origins only. First-boot secrets are random; deleting /data/.dory-secrets/ invalidates sessions and makes stored connection passwords undecryptable. If /data or /app/localdata is not writable the app runs from /tmp/dory-live/ and data does not survive container recreation (logged as WARNING). The demo sign-in is unavailable in docker mode, so there are no fixed demo credentials. It runs as a non-root user (1000:1000). Plain HTTP, trusted LAN only.
