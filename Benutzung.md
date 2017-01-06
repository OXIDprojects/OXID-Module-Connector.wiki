Nach erfolgreicher Installation siehst Du im OXID eShop Administrationsbereich -> Extensions -> Module einen neuen Eintrag "OXID Modul Connector".

Aktiviere dieses Modul und passe die Konfigurationseinstellungen nach Deinen Bedürfnissen an.

In der linken Navigationsleiste gibt es jetzt einen Eintrag "Connector". 

Wenn Du das erste Mal diesen Button benutzt, werden alle notwendigen Daten (Systemkern, aktueller Modul-Katalog usw.) herunter aktualisiert.

Sobald die Liste der verfügbaren Module angezeigt wird, kannst Du die Suche benutzen und nach Tags, Preis und installierten Modulen filtern.

Wenn ein Modul vom Hersteller nicht für den Download verfügbar gemacht wurde, erscheint ein Link zur Modulseite.

![](https://github.com/OXIDprojects/OXID-Module-Connector/blob/module/screenshot_omc.png)

## Den OXID Modul Connector über die Konsole benutzen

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