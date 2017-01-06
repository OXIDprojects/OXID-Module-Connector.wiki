After successful installation, in OXID eShop admin panel -> Extensions -> Modules you'll find a new entry "OXID module connector".

Activate this module and set the configuration options that fit your needs most.

On the left side bar, you'll now find a new entry "Connector".

When hitting this menu button the first time, all necessary data (ioly core, present module catalog etc.) will be downloaded.

As soon as the module list will be displayed, you will be able to search for available modules and even to filter these modules by tag, price and installed modules.

If a module is not available for download by vendor, there will be a link to the module page.

![](https://raw.githubusercontent.com/wiki/OXIDprojects/OXID-Module-Connector/Selection_037.png)

## Using OXID module connector via console

In this example, we'll search for the module "paypal" and install it:

``` sh
$ cd /var/www/myshop.de/
$ export IOLY_SYSTEM_BASE=/var/www/myshop.de/
$ export IOLY_SYSTEM_VERSION=4.10
$ php ioly.php addcookbook omc https://github.com/OXIDprojects/OXID-Modul-Connector/archive/recipes.zip
$ php ioly.php update
$ php ioly.php install oxcom/oxcom-omc latest
$ php ioly.php list
$ php ioly.php search paypal
$ php ioly.php show oxid/paypal
$ php ioly.php install oxid/paypal 3.2.1
````