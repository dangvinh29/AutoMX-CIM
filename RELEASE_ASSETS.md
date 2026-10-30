# Reproduction release assets

The local delivery contains these prepared files in its outer `release_assets/` directory:

- `AutoMX_CIM_runtime_inputs_20261030.tar.gz` — required PDK/tool/hard-IP/dataset inputs for a fresh complete run.
- `AutoMX_CIM_measurement_records_20261029.tar.gz` — optional detailed records of the completed final acquisition.

Public download URLs are pending upload by the team. This local package does not claim that assets have been published.
After uploading both assets to a public GitHub Release, run `python scripts/set_release_urls.py --release-url https://github.com/OWNER/REPO/releases/download/TAG`.
See [reproduction instructions](docs/REPRODUCIBILITY.md).
