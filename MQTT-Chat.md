# MorseLAB – MQTT Chat / Czat MQTT / MQTT-Chat

---

## 🇵🇱 Polski

### Czat przez MQTT

Urządzenie **MorseLAB** umożliwia komunikację między użytkownikami poprzez serwer **MQTT**, tworząc prosty czat oparty o topiki.

### Konfiguracja serwera

Dane serwera należy umieścić w pliku:

```bash
/configs/chat.txt
```

Struktura pliku:

```bash
adres_serwera
haslo
```

Przykład:

```bash
test.testmqtt.pl
password_mqtt
```

* **1 linia** – adres serwera MQTT
* **2 linia** – hasło dostępu
* **Nazwa użytkownika (login)** = ID urządzenia

### Konfiguracja pokoi (topików)

Prywatne pokoje (topiki MQTT) definiuje się w pliku:

```bash
rooms.txt
```

Przykład:

```bash
private1
private2
```

* Każda linia to osobny pokój (topic)
* Urządzenia podłączone do tego samego topiku mogą się ze sobą komunikować

### Ważne

* Podczas nadawania **nie słychać odbioru** – działa to jak w rzeczywistej łączności radiowej
* Wymagane jest poprawne połączenie z siecią Wi-Fi

---

## 🇬🇧 English

### MQTT Chat

The **MorseLAB** device can connect to an **MQTT server** and enable communication between users via a simple chat based on topics.

### Server configuration

Server settings must be placed in the file:

```bash
/configs/chat.txt
```

File structure:

```bash
server_address
password
```

Example:

```bash
test.testmqtt.pl
password_mqtt
```

* **Line 1** – MQTT server address
* **Line 2** – access password
* **Username (login)** = device ID

### Room (topic) configuration

Private rooms (MQTT topics) are defined in the file:

```bash
rooms.txt
```

Example:

```bash
private1
private2
```

* Each line represents a separate room (topic)
* Devices connected to the same topic can communicate with each other

### Important

* During transmission, **incoming messages are not heard** – similar to real radio communication
* A working Wi-Fi connection is required

---

## 🇩🇪 Deutsch

### MQTT-Chat

Das **MorseLAB**-Gerät kann sich mit einem **MQTT-Server** verbinden und eine einfache Chat-Kommunikation über Topics ermöglichen.

### Serverkonfiguration

Die Serverdaten müssen in folgender Datei gespeichert werden:

```bash
/configs/chat.txt
```

Dateistruktur:

```bash
server_adresse
passwort
```

Beispiel:

```bash
test.testmqtt.pl
password_mqtt
```

* **1. Zeile** – MQTT-Serveradresse
* **2. Zeile** – Zugriffspasswort
* **Benutzername (Login)** = Geräte-ID

### Raum-/Topic-Konfiguration

Private Räume (MQTT-Topics) werden in folgender Datei definiert:

```bash
rooms.txt
```

Beispiel:

```bash
private1
private2
```

* Jede Zeile entspricht einem Raum (Topic)
* Geräte im selben Topic können miteinander kommunizieren

### Wichtig

* Während des Sendens wird **kein Empfang wiedergegeben** – wie im echten Funkbetrieb
* Eine funktionierende WLAN-Verbindung ist erforderlich

---
