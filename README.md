# WaterSensors firmware

Signed firmware images for the LoRa water-tank monitoring system.

This repository holds **binaries only** -- no source, and no credentials.
Nodes fetch `latest_<role>.json` from the newest release:

    https://github.com/<owner>/<repo>/releases/latest/download/latest_tank.json
    https://github.com/<owner>/<repo>/releases/latest/download/latest_gateway.json

That URL always resolves to the current release, so a node never needs
reprovisioning between versions.

Each manifest carries an ECDSA P-256 signature over the version, build,
role, image URL, size and SHA-256. A node verifies that signature against
a public key compiled into the firmware it is already running, then
hash-checks the downloaded image before switching to it. An image that
fails either check is rejected and the running firmware is left alone --
which is why it is safe to publish these openly.
