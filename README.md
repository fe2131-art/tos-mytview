# mytview for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for mytview 0.4.13,
packaged unmodified from the official upstream Docker image.
Official site: https://mytview.com
Help / documentation: https://github.com/mytview/mytview-server
Source repository: https://github.com/fe2131-art/tos-mytview
Publisher: fe2131-art

## Package contents

The submitted package (`mytview-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `mytview-fe2131art.lang`, `mytview-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-mytview#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-mytview (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no telemetry, analytics, licence check or automatic update checks. The only fetch the server makes on its own is cast photos, from the addresses your .nfo files name, over HTTPS to allowlisted image hosts, cached locally; turn it off in Server > Libraries. Plex watched sync and federation with another MytView server only run after you connect them. It runs as a non-root user (1000:1000). There is no fixed default password: the first account you create becomes the owner. The web UI is plain HTTP (no TLS), so keep it on a trusted LAN only and never expose it directly to the internet. An empty library shows nothing yet: playback needs your own video files.

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no telemetry, analytics, licence check or automatic update checks. The only fetch the server makes on its own is cast photos, from the addresses your .nfo files name, over HTTPS to allowlisted image hosts, cached locally; turn it off in Server > Libraries. Plex watched sync and federation with another MytView server only run after you connect them. It runs as a non-root user (1000:1000). There is no fixed default password: the first account you create becomes the owner. The web UI is plain HTTP (no TLS), so keep it on a trusted LAN only and never expose it directly to the internet. An empty library shows nothing yet: playback needs your own video files.
