# Developer Guides

## Install

In the your project, clone the module:

```bash
mkdir app/code/Uneti
cd app/code/Unet/
git clone git@github.com:unetstudio/magento-2-social-share.git SocialShare
```

Install dependency packages:

```bash
cd app/code/Uneti/SocialShare
composer install
npm install
```

Setup:

```
php bin/magento module:enable Unet_SocialShare
php bin/magento setup:upgrade
php bin/magento setup:static-content:deploy
```