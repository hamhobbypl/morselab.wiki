# MorseLAB – BEACON 

---

## 🇵🇱 Polski

### Opis działania

Moduł **BEACON** w urządzeniu **MorseLAB** umożliwia stworzenie radiolatarni (beacona) po podłączeniu urządzenia do transceivera.

Urządzenie automatycznie nadaje zdefiniowany komunikat w określonych odstępach czasu, co pozwala na:

* testowanie propagacji,
* sprawdzanie zasięgu,
* identyfikację stacji.

---

### Konfiguracja

Konfiguracja znajduje się w pliku:

```text
/configs/beacon.txt
```

Plik składa się z **4 linii**:

```text
22
14
10
CQ CQ CQ CALL8SIGN TEST
```

### Znaczenie parametrów

1. **22** – prędkość nadawania znaków
   *(WPM – Words Per Minute)*

2. **14** – prędkość efektywna (Farnsworth)
   *(FWPM – z wydłużonymi odstępami między znakami)*

3. **10** – interwał nadawania
   *(co ile sekund powtarzany jest komunikat)*

4. **CQ CQ CQ CALL8SIGN TEST** – treść nadawanego komunikatu

---

### Prosigny

Moduł BEACON obsługuje **prosigny**, takie jak:
&lt;AR&gt; &lt;SK&gt; &lt;KN&gt; &lt;AS&gt; &lt;BK&gt;

Można je używać bezpośrednio w treści komunikatu.

---

### Wskazówki

* Upewnij się, że MorseLAB jest poprawnie podłączony do transceivera
* Dostosuj prędkości WPM/FWPM do swoich potrzeb
* Ustaw odpowiedni interwał, aby nie przeciążać pasma

---

## 🇬🇧 English

### Description

The **BEACON** module in **MorseLAB** allows you to create a radio beacon when connected to a transceiver.

The device automatically transmits a predefined message at fixed intervals, which can be used for:

* propagation testing,
* range checking,
* station identification.

---

### Configuration

Configuration is stored in:

```text
/configs/beacon.txt
```

The file contains **4 lines**:

```text
22
14
10
CQ CQ CQ CALL8SIGN TEST
```

### Parameters

1. **22** – character speed
   *(WPM – Words Per Minute)*

2. **14** – effective speed (Farnsworth spacing)
   *(FWPM – extended spacing between characters)*

3. **10** – transmission interval
   *(seconds between message repetitions)*

4. **CQ CQ CQ CALL8SIGN TEST** – transmitted message

---

### Prosigns

The BEACON module supports **prosigns**, such as:
&lt;AR&gt; &lt;SK&gt; &lt;KN&gt; &lt;AS&gt; &lt;BK&gt;

They can be used directly in the message.

---

### Tips

* Ensure MorseLAB is properly connected to your transceiver
* Adjust WPM/FWPM to your needs
* Set a reasonable interval to avoid excessive transmissions

---

## 🇩🇪 Deutsch

### Beschreibung

Das **BEACON**-Modul im **MorseLAB** ermöglicht die Erstellung einer Funkbake (Radiobake), wenn das Gerät an einen Transceiver angeschlossen ist.

Das Gerät sendet automatisch eine definierte Nachricht in regelmäßigen Abständen, z. B. für:

* Ausbreitungstests,
* Reichweitenprüfung,
* Stationsidentifikation.

---

### Konfiguration

Die Konfiguration befindet sich in:

```text
/configs/beacon.txt
```

Die Datei enthält **4 Zeilen**:

```text
22
14
10
CQ CQ CQ CALL8SIGN TEST
```

### Parameter

1. **22** – Zeichengeschwindigkeit
   *(WPM – Wörter pro Minute)*

2. **14** – effektive Geschwindigkeit (Farnsworth)
   *(FWPM – mit verlängerten Abständen)*

3. **10** – Sendeintervall
   *(Sekunden zwischen Wiederholungen)*

4. **CQ CQ CQ CALL8SIGN TEST** – gesendete Nachricht

---

### Prosigns

Das BEACON-Modul unterstützt **Prosigns**, wie:
&lt;AR&gt; &lt;SK&gt; &lt;KN&gt; &lt;AS&gt; &lt;BK&gt;

Diese können direkt im Text verwendet werden.

---

### Hinweise

* Stellen Sie sicher, dass MorseLAB korrekt mit dem Transceiver verbunden ist
* Passen Sie WPM/FWPM entsprechend an
* Wählen Sie ein sinnvolles Intervall, um das Band nicht zu überlasten

---
