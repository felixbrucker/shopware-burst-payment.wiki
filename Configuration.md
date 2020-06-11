## Plugin Configuration

![](assets/img/config.png)

The plugin config has several config options:
* Burst address: Enter your BURST-XXXX-XXXX-XXXX-XXXXX address in here. This address will be used to receive payments with.
* Burst wallet: Enter the wallet url to use to interact with the BURST blockchain in here. It is recommended to use a full node hosted by yourself.
* Transaction confirmation count: The number of confirmations of the BURST transaction to wait before marking an order as paid.
* Cancel unmatched orders after n minutes: Should no transaction be matched for an open order within this number of minutes the orders payment status will be set to cancelled automatically.


The plugin validates the Burst address when saving the configuration, as well as verifying if the configured wallet is reachable.

## Activating the payment method

![](assets/img/payment-method-list.png)
![](assets/img/payment-method-activate.png)

## Adding the payment method to the sales channel

![](assets/img/add-payment-method-to-sales-channel.png)