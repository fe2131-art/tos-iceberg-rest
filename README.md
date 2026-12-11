# iceberg-rest for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for iceberg-rest 1.6.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/apache/iceberg
Help / documentation: https://github.com/databricks/iceberg-rest-image
Source repository: https://github.com/fe2131-art/tos-iceberg-rest
Publisher: fe2131-art

## Package contents

The submitted package (`iceberg-rest-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `iceberg-rest-fe2131art.lang`, `iceberg-rest-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-iceberg-rest#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-iceberg-rest (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: as packaged the server makes no outbound connections (local SQLite catalog and local warehouse in the app data folder, no analytics or telemetry). Object storage (S3, Azure, GCS) or an external JDBC or Glue catalog is contacted only if an administrator reconfigures the CATALOG_* environment variables. This is the upstream reference / sample image for experimentation and testing. No authentication by upstream design and no fixed default credentials (the internal JDBC password is randomised on every start): anyone who can reach the port can read and change the catalog. Plain HTTP, trusted LAN only, never expose it to the internet.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: as packaged the server makes no outbound connections (local SQLite catalog and local warehouse in the app data folder, no analytics or telemetry). Object storage (S3, Azure, GCS) or an external JDBC or Glue catalog is contacted only if an administrator reconfigures the CATALOG_* environment variables. This is the upstream reference / sample image for experimentation and testing. No authentication by upstream design and no fixed default credentials (the internal JDBC password is randomised on every start): anyone who can reach the port can read and change the catalog. Plain HTTP, trusted LAN only, never expose it to the internet.
