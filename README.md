# rmfakecloud for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for rmfakecloud 0.0.33,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/ddvk/rmfakecloud
Help / documentation: https://ddvk.github.io/rmfakecloud/
Source repository: https://github.com/fe2131-art/tos-rmfakecloud
Publisher: fe2131-art

## Package contents

The submitted package (`rmfakecloud-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `rmfakecloud-fe2131art.lang`, `rmfakecloud-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-rmfakecloud#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-rmfakecloud (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no automatic external calls, sends no telemetry and performs no update checks. It contacts the myScript handwriting-recognition service (cloud.myscript.com) only if you configure a MyScript application key, and sends mail only through an SMTP server you configure; with nothing configured, nothing leaves the NAS. Screen sharing uses a public Google STUN server (stun.l.google.com:19302) by default when the tablet and browser are on the same network; set ICE_SERVERS to use your own TURN server. The tablet itself must be set up per the upstream device guide (rmfakecloud-proxy or hosts/DNS entries plus a reverse proxy) before it can sync; that setup is done on the tablet, not by this package. Sign in with the account created at first login in the web UI; there is no default password, and registration of further users is closed by default. The JWT signing secret is generated randomly at every start, so all logins are invalidated on restart and you must sign in (and re-register the tablet) again. The connection is plain HTTP, so keep port 19199 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the reMarkable or rmfakecloud projects. Healthcheck exemption: the scratch image ships no shell or probe tool and the binary has no probe mode; service start is verified by the live boot check instead.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no automatic external calls, sends no telemetry and performs no update checks. It contacts the myScript handwriting-recognition service (cloud.myscript.com) only if you configure a MyScript application key, and sends mail only through an SMTP server you configure; with nothing configured, nothing leaves the NAS. Screen sharing uses a public Google STUN server (stun.l.google.com:19302) by default when the tablet and browser are on the same network; set ICE_SERVERS to use your own TURN server. The tablet itself must be set up per the upstream device guide (rmfakecloud-proxy or hosts/DNS entries plus a reverse proxy) before it can sync; that setup is done on the tablet, not by this package. Sign in with the account created at first login in the web UI; there is no default password, and registration of further users is closed by default. The JWT signing secret is generated randomly at every start, so all logins are invalidated on restart and you must sign in (and re-register the tablet) again. The connection is plain HTTP, so keep port 19199 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the reMarkable or rmfakecloud projects.
