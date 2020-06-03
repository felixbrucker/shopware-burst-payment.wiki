This plugin can be installed via composer or as a .zip file via the administration.

### Release zip file

Obtain the latest release zip from [here](https://github.com/felixbrucker/shopware-burst-payment/releases/latest) and upload it in your shopware administration.

### Composer

```bash
composer require felixbrucker/shopware-burst-payment
cd vendor/felixbrucker/shopware-burst-payment && npm install && npm build
bin/console plugin:install --activate BurstPayment
bin/console cache:clear
```
