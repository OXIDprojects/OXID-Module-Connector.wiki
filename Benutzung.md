In diesem Beispiel zeigen wir, wie man nach dem Modul "PayPal" sucht und es installiert:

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