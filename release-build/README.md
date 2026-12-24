# Persians 0.9.13

Refresh the catalog flag to match the in-game artwork. Keep the existing Dominion fix and gameplay unchanged.

## Release on merge

Merging this change into the upstream main branch triggers **Release Persians 0.9.13**.
The workflow downloads the exact 0.9.12 release, verifies its ZIP and archive,
builds the package with the new lossless flag and checks its SHA-256 against the reviewed build.
It publishes persia-v0.9.13 in this repository, verifies the GitHub asset and then updates
garrison-publish.json. It preserves the selection tags and refuses a superseded version
or a conflicting asset. The catalog checks opted-in updates every 30 minutes.

Actions must be enabled and the job needs permission to write repository contents.
The workflow only runs for this release script on main or by manual dispatch.
If a run is interrupted, check the Actions log and retry it on main. A matching
release can be reused without uploading a second ZIP. Do not replace release assets.

## Local build

Use Python 3.13.3 on Windows with the published 0.9.12 ZIP.
Run this from the repository root in a fresh output directory.

    python release-build/catalog.py persia-0.9.12.zip --out dist

Expected SHA-256 for persia-0.9.13.zip

    a47decb1a65ec4aa9fa6888e54214ba1be19504f322573642b6b5149dea86eb8

The local build stops after validation. The publisher script is restricted to the upstream workflow.
