Welcome to the NetLicensingClient-javascript wiki!

sample node.js script

```
var client = require('netlicensing-client');

var context = new client.Context()
    .setUsername('your username')
    .setPassword('your password');

var licenseeNumber = 'your licensee number';
var productModule = 'your product module';

var validationParameters = new client.ValidationParameters();

client.LicenseeService
    .validate(context, licenseeNumber, validationParameters)
    .then(function (validationResult) {
        if (validationResult.getValidators()[productModule].valid) {
            // validation result = true
        } else {
            // validation result = false
        }
    });
```