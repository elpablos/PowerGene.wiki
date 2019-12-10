# Soubor .pwgen

Soubor *.pwgen je json soubor. Dle této konfigurace se nastavuje WPF aplikace, zobrazuje tlačítka či spouští skripty.

## Minimální konfigurace
~~~
{
  "IsDeveloper": false,
  "Path": "Minimum.pwgen",
  "Metadata": {
    "ProjectName": "Minimum"
  },
  "Scripts": {},
  "ProcessItem": {},
  "Items": {}
}
~~~
Tato minimalistická konfigurace jen otevře PowerGene s názvem projektu ale reálně nic neumí a neobsahuje žádná tlačítka.

* IsDeveloper (!)
  * Prozatím se v aplikaci nevyužívá - do budoucna bude skrývat spodní panel s PowerShell příkazy
* Path (!)
  * Relativní cesta k souboru
* Metadata (!)
  * Dodatečná data popisující daný projekt
  * "ProjectName" se zobrazuje v záhlaví aplikace
* Scripts
  * Sekce, kde jsou odkazy na jednotlivé skripty, které se budou spouštět ať už přes toolbar, tlačítka či kontextovou nabídku
* ProcessItem 
  * Sekce, kam se ukládají data detailu řádku (kontextové akce) aby skript mohl s touto informací dále pracovat
* Items
  * Přehled položek do záložky Items (modul PowerGene.Module.ItemList)

## Sekce Scripts

Sekce, kde jsou odkazy na jednotlivé skripty, které se budou spouštět ať už přes toolbar, tlačítka či kontextovou nabídku.
Konfigurace tlačítek.
~~~
  "Scripts": {
    "InitializeScript": {},
    "FileOperations": {},
    "SettingOperations": {},
    "Commands": {},
    "Modules": {}
  }
~~~

* InitializeScript
  * Skript, který aplikace vyvolá po startu
  * Slouží k zavádění modulů
* FileOperations
  * Akce v toolbaru, ve skupině File (např. Open, Save, aj.)
* SettingOperations
  * Akce v toolbaru, ve skupině Settings (např. Settings, aj.)
* Commands
  * Akce v toolbaru, ve skupině Commands(např. PowerShell ISE, Visual Code, Publish project, aj.)
* Modules
  * Sekce, která očekává položky dle modulů a v nich příslušné akce/commandy
  * Např. pro modul PowerGene.Module.ItemList se očekává sekce Items a v ní jednotlivé akce

## Inicializační skript a operace v toolbaru

~~~
  "Scripts": {
    "InitializeScript": {
      "Path": "Scripts/Core/Commands/Initialize-Script.ps1"
    },
    "FileOperations": {
      "Open": {
        "DisplayName": "Open",
        "Path": "Scripts/Core/FileOperations/Open-File.ps1",
        "HasData": true
      },
      "Save": {
        "DisplayName": "Save",
        "Path": "Scripts/Core/FileOperations/Save-File.ps1",
        "HasData": false
      }
    }
  }
~~~

* InitializeScript
  * očekává se právě jeden klíč "Path" s cestou k inicializačnímu skriptu
    * Path - cesta ke skriptu
* FileOperations/Settings/Commands
  * očekává se slovník jednotlivých akcí
  * jednotlivé akce obsahují 3 klíče, DisplayName, Path a HasData
    * Path - cesta ke skriptu
    * DisplayName - zobrazovaný název v toolbaru
    * HasData - zda se poskytnutá data budou zpětně číst v aplikaci
      * Jinými slovy, zda akce/command bude manipulovat se strukturou .pwgenu
      * viz Scripts/Core/FileOperations/Open-File.ps1

## Sekce Scripts - Modules

~~~
  "Scripts": {
    "Modules": {
      "Items": {
        "ShowItemDetail": {
          "DisplayName": "Show process detail",
          "Path": "Scripts/ItemList/Commands/Show-Item-Detail.ps1",
          "IsContext": true,
          "IsDefault": true
        },
        "ImportItems": {
          "DisplayName": "Import processes",
          "Path": "Scripts/ItemList/Commands/Import-Items.ps1",
          "IsContext": false,
          "IsDefault": false
        },
        "StopItemDetail": {
          "DisplayName": "Stop process",
          "Path": "Scripts/ItemList/Commands/Stop-Item-Detail.ps1",
          "IsContext": true,
          "IsDefault": false
        }
      }
    }
  }
~~~

* Výše uvedený příklad ukazuje nastavení commandů pro modul PowerGene.Module.ItemList - Sekce Items
  * Aplikace očekává klíče DisplayName, Path, IsContext, IsDefault
    * Path - cesta ke skriptu
    * DisplayName - zobrazovaný název v toolbaru
    * IsContext - zobrazuje se v kontextové nabídce
    * IsDefault - výchozí akce pro double-click v tabulce

[Domů](Home)
