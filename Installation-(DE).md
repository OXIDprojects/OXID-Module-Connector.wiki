Der OXID Modul Connector (OMC) kann über drei verschiedene Wege installiert werden:

## 1. per Download

1. [OXID Modul Connector herunterladen](https://github.com/OXIDprojects/OXID-Module-Connector/archive/module.zip)
2. Modul (oxcom-omc) in den Ordner modules/ der OXID eShop installation entpacken
3. Modul im Administrationsbereich aktivieren
4. Das war's schon!

## 2. per Composer

Folgende Zeilen zur `composer.json`-Datei hinzufügen:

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

## 3. per Konsole

OXID Modul Connector über die Konsole, per HTTP oder cURL herunter laden:

`curl -O https://raw.githubusercontent.com/ioly/ioly/core/ioly.php`

---

## Deinstallation

Du bist mit diesem Modul nicht glücklich? Schade! Natürlich kannst Du es genau so einfach wie jedes andere Modul deinstallieren:

1. Modul in der Liste der installierten Module deaktivieren
1. den Ordner modules/oxcom/omc löschen
1. im Admin-Bereich noch einmal die installierten Module prüfen - OMC sollte es nun nicht mehr geben