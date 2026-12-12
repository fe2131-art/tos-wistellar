# wistellar for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for wistellar 0.5.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/elebree/wistellar
Help / documentation: https://github.com/elebree/wistellar
Source repository: https://github.com/fe2131-art/tos-wistellar
Publisher: fe2131-art

## Package contents

The submitted package (`wistellar-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `wistellar-fe2131art.lang`, `wistellar-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-wistellar#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-wistellar (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: on first start only, Wistellar downloads the IEEE OUI vendor list from standards-oui.ieee.org and the MCC/MNC operator list from mcc-mnc.net into its database before answering requests, so the NAS needs internet for that first start; no survey data is sent. Your browser loads the OpenFreeMap base map from tiles.openfreemap.org when you view the map. There is no telemetry, analytics or update check. There is no self-registration and no default password: first start creates the admin account with a random password stored only in data/initial-admin.txt in the app data folder. Keep http://<NAS>:18963/ on a trusted LAN only and never forward it: plain HTTP, and survey data is location data.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: on first start only, Wistellar downloads the IEEE OUI vendor list from standards-oui.ieee.org and the MCC/MNC operator list from mcc-mnc.net into its database before answering requests, so the NAS needs internet for that first start; no survey data is sent. Your browser loads the OpenFreeMap base map from tiles.openfreemap.org when you view the map. There is no telemetry, analytics or update check. There is no self-registration and no default password: first start creates the admin account with a random password stored only in data/initial-admin.txt in the app data folder. Keep http://<NAS>:18963/ on a trusted LAN only and never forward it: plain HTTP, and survey data is location data.
