# Changelog - Computop Paymet Connector for Magento 2

### Unreleased
* Improved validation of returns and notifications, a configured HMAC key is now required
* HMAC key and encryption password are now stored encrypted, existing values are converted by setup:upgrade
* Added test mode option for Przelewy24 direct mode (default: off), test systems have to enable it
* Added order comment when a payment is received for a canceled order
* Removed unused route computop/onepage/notify
* Improved output escaping in templates
* Prevented multiple submits of the order review page, a repeated submit now leads to the success page
* Fixed Ratepay orders without tax, the VAT information is now only sent for orders with tax
* Fixed Ratepay basket amount for discounts that are applied on prices excluding tax
* After the update setup:upgrade and setup:di:compile are required

### 1.3.3
* Changed order handling with browser back/forward buttons

### 1.3.2
* Added PayPal Express default shipping cost config

### 1.3.1
* Added compatibility to Magento 2.4.9 and PHP 8.5

### 1.3.0
* Implemented DeviceToken mechanic for Ratepay payment methods
* Changed success status detection
* Fixed problem with creditcard silent mode

### 1.2.9
* security hardening
* Added pre- and suffix to transID

### 1.2.8
* Added Wero payment method
* Added default config values
* Fixed session problem with race condition in checkout

### 1.2.7
* Fixed Ratepay payments

### 1.2.6
* Added AES encryption

### 1.2.5
* Added payment method Przelewy24

### 1.2.4
* Removed CredentialOnFile parameter from CC payments

### 1.2.3
* Added Ratepay legal texts
* Send transaction id in orderDesc param

### 1.2.2
* Save cc data from notify call in order db table
* Added payment methods Ratepay direct debit and Ratepay invoice
* Added compatibility for Magento 2.4.8

### 1.2.1
* Hotfix: Changed status in Cronjob to pending_payment

### 1.2.0
* Added new order status handling "pending payment"
* Add extended cancel condition in the cronjob and set final cronjob timing

### 1.1.1
* Fixed digital goods orders for several payment methods

### 1.1.0
* Removed Giropay payment method
* Added Back-/Cancel-URLs to API requests and payment cancel handling
* Moved template parameter from Data to unencrypted

### 1.0.9
* Introducing iDeal V2
* Added PayType parameter for GMO acquirer
* Fixed problem with currencies without decimals

### 1.0.8
* Added language to creditcard form

### 1.0.7
* Fixed problem with config being taken from wrong scope for backend actions like capture and refund

### 1.0.6
Released 2024-09-16
* Added test mode for PayPal Express
* Added configuration for PayPal Express Livemode

### 1.0.5
Released 2024-09-11
* Added new payment method Amazon Pay
* Added new payment method easycredit
* Added use od order increment id as transaction id, where possible

### 1.0.4
Released 2024-08-05
* Added new mandatory parameters to credit card request

### 1.0.3
Released 2024-07-01
* Refactored RefNr and TransID for compatibility with iDeal 2.0

### 1.0.2
Released 2024-06-17
* Fixed issue with attribute identity

### 1.0.1
Released 2024-06-15
* Compatibility with Magento 2.4.7 established

### 1.0.0
Released 2024-06-11
* Initial Release
