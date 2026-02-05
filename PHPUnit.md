This is a WIP:

- How to run tests is described in the README.md
- Tests are based on PHPUnit and use the WordPress tests as a base
- The base class for almost all tests is the CommonsBooking\Tests\Wordpress\CustomPostTypeTest class
- AJAX Tests need to be run differently and inherit from the \WP_Ajax_UnitTestCase
