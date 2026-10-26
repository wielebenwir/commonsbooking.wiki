Follow the core releases under [https://make.wordpress.org/core/](https://make.wordpress.org/core/) . Before a new version is published, multiple RC (release candidates) will be published in advance. You can use those for E2E testing

# When a new major release is announced
* Create an issue in which you mention the upcoming release date
* Create a corresponding pull request in the pattern "enhancement/issue-XXXX" and replace the XXXX with the number of the issue that you just created

# When a release candidate is published
* Edit .wp-env.json & .wp-env.test.json and replace the version in "Core" with a URL to the latest RC
* Wait for the E2E tests to finish and check the screenshots of the "Tested" runs (the tested keyword stands for the version mentioned in the "core" tab, for the other versions that value is overwritten)
* Repeat for every new RC 

# When a new major version is released
* Edit .wp-env.json & .wp-env.test.json in the branch to contain the new version number instead of the URL (e.g. "Wordpress/Wordpress#6.5" )
* Wait for E2E tests to finish and check the screenshots
* Bump the "Tested up to" version in the readme.txt
* Merge the branch into master

We do not currently have any way of updating the readme.txt independent of a version update using GitHub. Either do the update using SVN or wait for the next release.