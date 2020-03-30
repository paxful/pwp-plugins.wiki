# Pay with Paxful Magento2 plugin
# Installation and configuration guide

To set up and configure Magento2 plugin for your Paxful payments, follow these steps:

1. Unzip the archive with the plugin in the directory _/app/code_, to the server on which Magento2 is installed.

2. Go to Magento2 root folder and enter the following commands to enable the module:

`php bin/magento module:enable Paxful_Payments --clear-static-content`

`php bin/magento cache:clean`

3. Delete content from _/generated_ directory.

4. Configure Paxful Payments for Magento 2:

4.1. Launch Magento 2 and go to **Stores** → **Configuration** → **Sales** → **Payment Methods**.

4.2. In the Payment methods list click Paxful to expand.

4.3. Setup Merchant properties such as Merchant Id, API key, API secret, Bitcoin address  and click **Save Config**.

![](https://github.com/paxful/pwp-plugins/blob/master/pwp-woocommerce/manual_images/pwp_magento2_manual_01.png)

**Note:** Merchant Id and API key can be found in your Merchant Dashboard in the Customization Panel.

![](https://github.com/paxful/pwp-plugins/blob/master/pwp-woocommerce/manual_images/pwp_magento2_manual%2002.png)

API secret is created and displayed once after the creation of the merchant in **Account** → **Settings** → **Developer**. Save this key for future reference.

![](https://github.com/paxful/pwp-plugins/blob/master/pwp-woocommerce/manual_images/pwp_magento2_manual%2003.png)

Bitcoin address is displayed in **Wallet** page.

![](https://github.com/paxful/pwp-plugins/blob/master/pwp-woocommerce/manual_images/pwp_magento2_manual%2004.png)