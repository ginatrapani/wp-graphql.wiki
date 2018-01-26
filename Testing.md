## Run a Single Test

`$ vendor/bin/codecept run wpunit PostObjectConnectionQueriesTest:testPostHasPassword -d`

## Debugging Tests

To output debugging info, use:

`codecept_debug( $my_var );`

## Post Test Cleanup

When you're done testing, if you run 

`$ rm -rf composer.lock vendor && composer install --no-dev` 

then it should remove the test files.
