# MorseLAB – Konfiguracja Wi-Fi / Wi-Fi Setup / WLAN-Konfiguration

---

## 🇵🇱 Polski

### Konfiguracja połączenia Wi-Fi

Aby połączyć urządzenie **MorseLAB** z siecią Wi-Fi, należy dodać dane sieci do pliku:

```
/configs/networks.txt
```

na karcie SD.

### Format pliku

Plik powinien mieć następującą strukturę:

```
#ssid haslo
GUEST ababababab
APPRO ababababab
Zyxel_1361 adadadadad
```

* Każda linia to jedna sieć Wi-Fi
* Pierwsza linia (z `#`) to komentarz
* Format: `SSID SPACJA HASŁO`

### Ważne informacje

* Urządzenie działa tylko z sieciami **2.4 GHz**
* Sieci **mesh** mogą powodować problemy z połączeniem

  * w takim przypadku zaleca się:

    * utworzenie osobnej sieci na jednym access poincie
    * lub hotspotu w telefonie
* **Spacje nie są dozwolone**:

  * ani w nazwie sieci (SSID)
  * ani w haśle

### Materiał wideo (instrukcja)

https://youtu.be/IoOB65ZdCKU?si=sLnMqyNSv0Rg1Xtw

---

## 🇬🇧 English

### Wi-Fi Configuration

To connect your **MorseLAB** device to Wi-Fi, you need to add your network credentials to the file:

```
/configs/networks.txt
```

on the SD card.

### File format

The file should follow this structure:

```
#ssid password
GUEST ababababab
APPRO ababababab
Zyxel_1361 adadadadad
```

* Each line represents one Wi-Fi network
* The first line (starting with `#`) is a comment
* Format: `SSID SPACE PASSWORD`

### Important notes

* The device works only with **2.4 GHz Wi-Fi networks**
* **Mesh networks** may cause connectivity issues

  * in such cases, it is recommended to:

    * create a dedicated network on a single access point
    * or use a mobile hotspot
* **Spaces are not allowed**:

  * in the network name (SSID)
  * or in the password

### Video guide

https://youtu.be/IoOB65ZdCKU?si=sLnMqyNSv0Rg1Xtw

---

## 🇩🇪 Deutsch

### WLAN-Konfiguration

Um das **MorseLAB**-Gerät mit einem WLAN zu verbinden, müssen die Zugangsdaten in die Datei:

```
/configs/networks.txt
```

auf der SD-Karte eingetragen werden.

### Dateiformat

Die Datei sollte folgende Struktur haben:

```
#ssid passwort
GUEST ababababab
APPRO ababababab
Zyxel_1361 adadadadad
```

* Jede Zeile entspricht einem WLAN-Netzwerk
* Die erste Zeile (mit `#`) ist ein Kommentar
* Format: `SSID LEERZEICHEN PASSWORT`

### Wichtige Hinweise

* Das Gerät unterstützt nur **2.4 GHz WLAN**
* **Mesh-Netzwerke** können Probleme verursachen

  * in diesem Fall empfiehlt es sich:

    * ein separates Netzwerk auf einem einzelnen Access Point zu erstellen
    * oder einen mobilen Hotspot zu verwenden
* **Leerzeichen sind nicht erlaubt**:

  * weder im Netzwerknamen (SSID)
  * noch im Passwort

### Videoanleitung

https://youtu.be/IoOB65ZdCKU?si=sLnMqyNSv0Rg1Xtw

---
