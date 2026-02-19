CommonsBooking is built in CI using the build-plugin action which calls the bin/build-zip.sh. 
The script calls all necessary tools to build the plugin and copies the needed files into the build/commonsbooking folder.
The build script is called when:
- Building the plugin for Release on wordpress.org
- Building the zip files for uploading to builds.commonsbooking.org upon PR
- Building for E2E tests (in CI, the builds folder is used see the tests/cypress/wordpress-files/e2e-override.json)