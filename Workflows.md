# why does the zip-pr / benchmark workflow always fail?

Because it pushes data to our FTP server. When you were to fork the PR, you could extract the login to our FTP server. It is not a big security risks since only build files are stored there, but we still want to avoid it. The workflow file could be modified to supply the zip file as an artifact though. This has not been done yet.

# Why are E2E tests testing with PHP 8.5, but PHPUnit only runs on PHP 8.4?

Because as of now (19.03.2026), the [PHPUnit version used by WordPress](https://make.wordpress.org/core/handbook/references/phpunit-compatibility-and-wordpress-versions/) does not support PHP 8.5.

# Why do all workflows require approval, even when I have contributed before?

Because we are using [self hosted runners](https://docs.github.com/de/actions/how-tos/manage-runners/self-hosted-runners/add-runners), albeit only for performance tests but still we don't want users who just created a small edit to be able to execute any code on the self hosted runners. Although we are open for suggestions to make it more secure.