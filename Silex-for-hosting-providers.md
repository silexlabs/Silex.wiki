> This page is a work in progress

Links
* [issue #803: add custom unifile services](https://github.com/silexlabs/Silex/issues/803)
* [issue #691: Publish to a hosting directly](https://github.com/silexlabs/Silex/issues/691)
* [milestone #4: Silex for hosting companies](https://github.com/silexlabs/Silex/milestone/4)
* [PR #11: hosting providers](https://github.com/lexoyo/Silex/pull/11)
* [PR #802: add custom unifile services](https://github.com/silexlabs/Silex/pull/802)
* [Example of a custom Silex integration](https://github.com/lexoyo/silex-for-hosting-company)


As @godzone talked about it, hosting companies need to have their users save their websites to their purchased space at the hosting company. 

## Publish to a hosting directly

The idea we have is to create a service dedicated to each company, which wraps a unifile service and changes the read/write operation's root folder depending on the user. One thing to consider is that a user can have the right to write to several different accounts.

We have considered wrapping the fs service to write to a mounted drive on the silex server, and @JbIPS is working on a secured service which writes with the user access rigths. SFTP seems the easier to wrap without security issue, but the hosting company needs to provide to Silex the user's FTP accounts and credentials

## Silex config

the idea is to have a separate repository, with Silex as a npm dependency

package.json
```
...
  "dependencies": {
    "silex": "github:silexlabs/Silex#master",
    "myunifileconnector": "github:you/yourunifileconnector#master"
  }
...
```

index.js file:

```
const SilexServer = require('./silex');
const config = require('silex/EnvVarsConfig');
const silex = new SilexServer(config);
// add unifile connectors
silex.ceRouter.addService(...)
// add custom routes
silex.app.get(...)
```
