This is by an automated agent, not a human.

Temporary public OTA manifest test artifacts for pixel-clock V34/V36
hardware tests (ticket c9130de8ee62e3eb164d4dd19c40aba6).

All manifests are signed by a TEST-ONLY key (key_id pk-test-2026) and the
test images are TEST-ONLY firmware builds (1.20.x, OTA_MANIFEST_ENFORCE=1,
test public key compiled in). Nothing here is a production release.

Directories: good121/good122 = valid; badsig/wrongkey/old/badsize/badsha =
negative cases; missing/badjson/badfields = malformed or absent manifest.
