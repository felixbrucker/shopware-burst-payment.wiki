### Requirements:
* Shopware >= 6.2.0 with scheduled tasks configured
* PHP >= 7.2
* BURST address
* BURST wallet (full node)

A BURST address can be obtained when creating an account on any BURST wallet. See [here](https://burstwiki.org/en/getting-started) for further information.

_While it is recommended to run your own BURST full node, online wallets can be used as well._

### Supported Shop currencies

The plugin retrieves the latest BURST prices every 10 minutes via the [Coingecko](https://www.coingecko.com) API. 

Currently the following currencies are supported by CoinGecko: 'USD', 'AED', 'ARS', 'AUD', 'BDT', 'BHD', 'BMD', 'BRL', 'CAD', 'CHF','CLP', 'CNY', 'CZK', 'DKK', 'EUR', 'GBP', 'HKD', 'HUF', 'IDR', 'ILS', 'INR', 'JPY', 'KRW', 'KWD', 'LKR', 'MMK', 'MXN', 'MYR', 'NOK', 'NZD', 'PHP', 'PKR', 'PLN', 'RUB', 'SAR', 'SEK', 'SGD', 'THB', 'TRY', 'TWD', 'UAH', 'VEF', 'VND', 'ZAR', 'XDR', 'XAG', 'XAU'


### Plugin Version Support Matrix
 
| Version 	| Requirements               	|
|---------	|----------------------------	|
| 1.0.0    	| Min. Shopware 6.2, PHP 7.2+ 	|