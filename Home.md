![NetLicensing JavaScript Client](https://netlicensing.io/img/netlicensing-stage-banner-01.png)

Welcome to the NetLicensingClient-javascript Wiki!

Please find below some examples, how to use this library.

## How to use the library with node.js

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