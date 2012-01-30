1. Update version
1. Update supported application versions
1. Run `./build.sh staging`
1. Run `openssl sha1 scriptish-x.y.z.xpi` and update the sha1 in the update.rdf
1. Sign update manifest
1. Verify update manifest against key
1. Update [[Version History]]