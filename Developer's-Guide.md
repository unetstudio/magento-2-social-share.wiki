# Developer Guides

## Install

In the your project, clone the module:

```bash
mkdir app/code/Unet
cd app/code/Unet/
git clone git@github.com:unetstudio/magento-2-social-share.git SocialShare
```

Install dependency packages:

```bash
cd app/code/Unet/SocialShare
composer install
npm install
```

Setup:

```
php bin/magento module:enable Unet_SocialShare
php bin/magento setup:upgrade
php bin/magento setup:static-content:deploy
```

Enable

Go to Admin > Store > Configuration > Unet Studio > Social Share:

- In General section, set value of Global Mode to 'Yes' to enable share toolbar in all pages, else the share toolbar just show by a widget.
