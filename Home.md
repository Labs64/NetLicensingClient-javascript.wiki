![NetLicensing JavaScript Client](https://netlicensing.io/img/netlicensing-stage-banner-01.png)

Welcome to the NetLicensingClient-javascript Wiki!

Please find below some examples, how to use this library.

## How to use the library with node.js

```javascript
var client = require('netlicensing-client');

//create basic auth context
var context = new client.Context()
    .setUsername('YOUR_NETLICENSING_USERNAME')
    .setPassword('YOUR_NETLICENSING_PASSWORD');
// ... or ...
//create api auth context
var context = new NetLicensing.Context()
    .setApiKey("YOUR_NETLICENSING_API_KEY")
    .setSecurityMode(NetLicensing.Context.APIKEY_IDENTIFICATION);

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

### Create product
```javascript
var product = new NetLicensing.Product()
    .setNumber('PRODUCT_NUMBER')
    .setName('PRODUCT_NAME')
    .setVersion('PRODUCT_VERSION')
    .setActive(true); //boolean value true|false

// send request using NetLicensing RESTful API
NetLicensing.ProductService.create(context, product)
    //ProductService.create returns promise with product entity
    .then(function (product) {
        console.log(product.getProperties());
    })
```

### Get product
```javascript
NetLicensing.ProductService.get(context, 'PRODUCT_NUMBER')
    //ProductService.get returns promise with product entity
    .then(function (product) {
        console.log(product.getProperties());
    })
```

```javascript
```

```javascript
```

```javascript
```

```javascript
```

```javascript
```

```javascript
```

```javascript
```

```javascript
```

```javascript
```

```javascript
```

```javascript
```

```javascript
```

```javascript
```

```javascript
```

```javascript
```

```javascript
```

```javascript
```

```javascript
```

```javascript
```

```javascript
```
