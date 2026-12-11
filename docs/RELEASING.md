# Release procedure

1. Select an explicitly approved build; retain its exact source and reproducible build script, and publish the reviewed source corresponding to the release under GPL-3.0-only, preserving applicable third-party license notices. Check bundled dependencies and assets for redistribution permissions, and exclude secrets and private data.
2. Run the full regression suite, including AI pace, wall contacts, vehicle collisions, save migration and multiplayer network stress. Record results and distinguish simulated tests from device tests.
3. Verify Android package identity, monotonically increasing version code, release signing certificate continuity, supported SDK levels and 16 KB native-library and packaging alignment.
4. Test installation and updates on supported Android hardware; check frame pacing, thermal behavior and multiplayer on the Galaxy A26 or equivalent target device.
5. Generate SHA-256 checksums for the signed APK (and AAB when applicable). Never upload signing keys or credentials.
6. Create a draft GitHub release with the exact build version and attach the approved APK, checksum and release notes, and provide the complete corresponding source and build instructions as required by GPLv3. Mark experimental builds as pre-releases.
7. Publish only after approval. Keep prior stable releases available for reference; downgrades may require reinstalling and may affect saves.

Google Play distribution should use the approved signed AAB through Play Console. Verify current Play requirements before submission.

## Release notes template

- Version / version code:
- Changes:
- Regression results:
- Device test results:
- Known issues:
- Installation and save compatibility:
- SHA-256:
