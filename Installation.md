# Installation

There are three ways to install the OXID module connector.

## Download

1. [download OXID Modul Connector](https://github.com/OXIDprojects/OXID-Module-Connector/archive/recipes.zip)
2. Extract module (oxcom-omc) to the /modules directory
3. Activate module
4. That´s it!

## Composer

Add the following lines for you `composer.json`.

``` json
{
  "repositories": {
    "OXIDprojects/OXID-Module-Connector": {
      "type": "vcs",
      "url": "https://github.com/OXIDprojects/OXID-Module-Connector.git"
    }
  }
}
````

## Console

Download OXID module connector core via console or via HTTP or:

`curl -O https://raw.githubusercontent.com/ioly/ioly/core/ioly.php`

Using OXID module connector via console. In this example, we'll search for an module and install this:

``` sh
$ cd /var/www/myshop.de/
$ export IOLY_SYSTEM_BASE=/var/www/myshop.de/
$ export IOLY_SYSTEM_VERSION=4.10
$ php ioly.php update
$ php ioly.php install oxcom/oxid-module-connector latest
$ php ioly.php list
$ php ioly.php search paypal
$ php ioly.php show oxid/paypal
$ php ioly.php install oxid/paypal 3.2.1