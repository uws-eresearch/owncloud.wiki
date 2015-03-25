# Cr8it installation and configuration
## Installation
### Dependencies
Cr8it now depends on ownCloud 7. Follow the relevant installation instructions at [ownCloud documenation](https://doc.owncloud.org/) to install ownCloud 7.
### Cr8it installation
As of today (25/03/2015) there is a Cr8it beta release available [here](https://github.com/uws-eresearch/owncloud/releases/tag/OC-7-1.0-beta). You may install that by downloading the release and copying it to the ownCloud apps folder.
```
$ sudo su
$ cd ~
$ wget https://github.com/uws-eresearch/owncloud/archive/OC-7-1.0-beta.tar.gz
$ tar -xvzf OC-7-1.0-beta.tar.gz
$ cp -r owncloud-OC-7-1.0-beta/apps/crate_it /var/www/[owncloud_dir]/apps/
```
Now select Apps from the Files menu at top right corner of the ownCloud home page. You will see a list of apps available for you to use. Find and click on Cr8it. On the Cr8it page, click on enable button to enable the plugin.

### Cr8it configuration
The Cr8it App configuration file is located on the Owncloud server here: /var/www/[owncloud_dir]/data/cr8it_config.json.

A sample configuration file is available [here](https://github.com/uws-eresearch/owncloud/blob/oc7/apps/crate_it/sample_cr8it_config.json). As you may have already noticed, `"search-provider"` configuration items has been added. It allows user to choose a preferred search provider. In the sample file, there are 2 search providers(`mint` and `fml`) specified and more providers can be added if required.
`"publish endpoints"` item is no longer used. It's left for backward reference. 