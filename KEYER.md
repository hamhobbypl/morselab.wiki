# MorseLAB – KEYER

---

## 🇵🇱 Polski

### Opis działania

Tryb **KEYER** w urządzeniu **MorseLAB** umożliwia ręczne nadawanie kodu Morse’a przy użyciu manipulatora.

Działa jak interaktywny terminal nadawczy:

* odbiera sygnały od operatora,
* wyświetla je jako tekst na ekranie,
* opcjonalnie zapisuje je do logu,
* może sterować zewnętrznym transceiverem.

Tryb dostępny jest w menu `KEYER`.

---

### Wejście do trybu

Po wybraniu **KEYER**:

* czyszczony jest ekran,
* ustawiany jest kursor,
* wyświetlana jest aktualna prędkość **WPM**,
* uruchamiane jest ciągłe odbieranie sygnału Morse’a.

**Krótkie naciśnięcie przycisku** – powrót do menu.

---

### Jak działa nadawanie

Urządzenie w sposób ciągły:

1. odbiera sygnał z manipulatora,
2. przekształca go w znaki tekstowe,
3. wyświetla je na ekranie,
4. zapisuje je do bufora logu,
5. po chwili bezczynności zapisuje całą linię.

Operator nadaje Morse’a → urządzenie pokazuje tekst w czasie rzeczywistym.

---

### Współpraca z transceiverem (TRX)

Tryb **KEYER** umożliwia bezpośrednią współpracę z zewnętrznym transceiverem.

#### Podłączenie

* transceiver należy podłączyć do złącza **TRX** w urządzeniu **MorseLAB**,
* MorseLAB generuje sygnał kluczowania (KEY).

#### Konfiguracja transceivera

Aby zapewnić poprawne działanie:

* w transceiverze należy **wyłączyć wewnętrzny keyer** (`KEYER OFF`),
* radio powinno pracować w trybie **straight key**.

👉 MorseLAB pełni wtedy funkcję keyera.

---

### Praca QSO

W tym trybie możliwe jest prowadzenie łączności (**QSO**) przez radio:

Operator może:

* nadawać ręcznie z manipulatora,
* korzystać z podglądu tekstu na żywo,
* zmieniać prędkość (**WPM**) w trakcie nadawania,
* korzystać z makr.

---

### Prosigny

Obsługiwane są prosigny:

* `AR`
* `SK`
* `KN`
* `AS`
* `BK`

Wyświetlane i zapisywane są w formie czytelnej (np. `<AR>`).

---

### Regulacja prędkości

**Długie przytrzymanie przycisku** uruchamia regulację:

* zmiana prędkości nadawania,
* natychmiastowe zastosowanie nowych ustawień,
* widoczny tryb regulacji.

**Zakres:**

* min: **3 WPM**
* max: **50 WPM**

---

### Regulacja podczas QSO

* działa natychmiast,
* nie przerywa nadawania,
* umożliwia dopasowanie do korespondenta.

---

### Makra

Możliwe jest korzystanie z gotowych komunikatów:

* ładowane z pliku konfiguracyjnego,
* każda linia to osobne makro,
* przydatne do:

  * CQ
  * raportów
  * zakończeń (73)

---

### Logowanie

Mechanizm logu:

* tekst zapisywany w blokach,
* nadmiarowe spacje są pomijane,
* zapis po kilku sekundach bezczynności,
* zapis przy wyjściu z trybu.

---

### Podgląd logu

Długie naciśnięcie na pozycji **KEYER** w menu:

* otwiera zapisane komunikaty,
* lub wyświetla informację o braku logu.

---

### Sterowanie przyciskiem

* **krótkie naciśnięcie** – wyjście z trybu,
* **długie przytrzymanie** – regulacja prędkości.

---

### Po wyjściu

* zapis bieżących danych,
* odświeżenie ekranu,
* powrót do menu.

---

### Podsumowanie

Tryb **KEYER** umożliwia:

* ręczne nadawanie Morse’a,
* pracę z transceiverem (TRX),
* prowadzenie QSO,
* podgląd tekstu na żywo,
* korzystanie z makr,
* regulację prędkości w czasie rzeczywistym,
* logowanie transmisji.

---

## 🇬🇧 English

### Description

The **KEYER** mode in **MorseLAB** allows manual Morse code transmission using a paddle/key.

It acts as an interactive transmit terminal:

* receives operator input,
* displays it as text,
* optionally logs it,
* can control an external transceiver.

---

### Entering the mode

When entering **KEYER**:

* the screen is cleared,
* cursor is initialized,
* current **WPM** is displayed,
* continuous input starts.

**Short press** – exit to menu.

---

### Manual sending

The device continuously:

1. reads paddle input,
2. converts it to text,
3. displays it,
4. buffers it,
5. saves after inactivity.

---

### Transceiver integration (TRX)

#### Connection

* connect radio to **TRX** port,
* MorseLAB provides keying signal.

#### Configuration

* disable internal keyer (`KEYER OFF`),
* use straight key mode.

👉 MorseLAB becomes the keyer.

---

### QSO operation

* real radio operation possible,
* live decoded text,
* adjustable speed during transmission,
* macro support.

---

### Prosigns

Supported:

* `AR`, `SK`, `KN`, `AS`, `BK`

Displayed as `<AR>` etc.

---

### Speed control

**Long press**:

* adjust WPM,
* instant effect,
* visible mode.

Range: **3–50 WPM**

---

### Speed during QSO

* real-time change,
* no interruption,
* easy adaptation.

---

### Macros

* loaded from config file,
* each line = message,
* useful for CQ / reports / 73.

---

### Logging

* grouped text blocks,
* no duplicate spaces,
* saved after inactivity or exit.

---

### Log preview

Long press on menu item:

* shows stored logs or empty message.

---

### Button behavior

* short – exit,
* long – speed adjust.

---

### Summary

KEYER mode provides:

* manual sending,
* TRX operation,
* QSO capability,
* macros,
* live preview,
* logging,
* real-time speed control.

---

Oto uzupełniona i spójna wersja niemieckiej sekcji – wyrównana poziomem szczegółowości do 🇵🇱 i 🇬🇧:

---

## 🇩🇪 Deutsch

### Beschreibung

Der **KEYER-Modus** im Gerät **MorseLAB** ermöglicht das manuelle Senden von Morsecode mit einem Paddle bzw. Manipulator.

Er funktioniert wie ein interaktives Sendeterminal:

* empfängt Signale vom Operator,
* wandelt sie in Text um,
* zeigt sie in Echtzeit auf dem Display an,
* kann sie optional protokollieren,
* kann einen externen Transceiver steuern.

Der Modus ist im Menü unter `KEYER` verfügbar.

---

### Einstieg in den Modus

Beim Start des **KEYER-Modus**:

* wird der Bildschirm gelöscht,
* der Cursor initialisiert,
* die aktuelle Geschwindigkeit (**WPM**) angezeigt,
* die kontinuierliche Eingabe gestartet.

**Kurzer Tastendruck** – Rückkehr ins Menü.

---

### Funktionsweise beim Senden

Das Gerät arbeitet kontinuierlich:

1. liest das Signal vom Manipulator,
2. wandelt es in Textzeichen um,
3. zeigt diese auf dem Display an,
4. speichert sie im Log-Puffer,
5. speichert die Zeile nach kurzer Inaktivität.

Der Operator sendet Morsecode → MorseLAB zeigt den Text in Echtzeit an.

---

### Zusammenarbeit mit Transceiver (TRX)

Der **KEYER-Modus** unterstützt den direkten Betrieb mit einem externen Transceiver.

#### Anschluss

* der Transceiver wird an den **TRX-Port** von **MorseLAB** angeschlossen,
* MorseLAB erzeugt das Tastsignal (KEY).

#### Konfiguration des Transceivers

Für korrekten Betrieb:

* interner Keyer im Funkgerät **deaktivieren** (`KEYER OFF`),
* Funkgerät im Modus **Straight Key** betreiben.

👉 MorseLAB übernimmt die Funktion des Keyers.

---

### QSO-Betrieb

In diesem Modus ist echter Funkbetrieb (**QSO**) möglich:

Der Operator kann:

* manuell senden,
* den dekodierten Text live verfolgen,
* die Geschwindigkeit (**WPM**) während des Sendens ändern,
* Makros verwenden.

---

### Prosignale

Unterstützte Prosignale:

* `AR`
* `SK`
* `KN`
* `AS`
* `BK`

Anzeige und Speicherung in lesbarer Form, z. B. `<AR>`.

---

### Geschwindigkeitsregelung

**Langer Tastendruck** aktiviert den Einstellmodus:

* Anpassung der Sendegeschwindigkeit,
* sofortige Übernahme,
* sichtbarer Einstellmodus.

**Bereich:**

* Minimum: **3 WPM**
* Maximum: **50 WPM**

---

### Anpassung während QSO

* wirkt sofort,
* unterbricht das Senden nicht,
* ermöglicht Anpassung an den Funkpartner.

---

### Makros

Vordefinierte Nachrichten können verwendet werden:

* geladen aus einer Konfigurationsdatei,
* jede Zeile entspricht einem Makro,
* geeignet für:

  * CQ-Rufe
  * Rapporte
  * Abschluss (z. B. 73)

---

### Logging

Das Log-System:

* speichert Text in Blöcken,
* entfernt doppelte Leerzeichen,
* speichert nach einigen Sekunden Inaktivität,
* speichert beim Verlassen des Modus.

---

### Log-Anzeige

Langer Tastendruck auf **KEYER** im Menü:

* zeigt gespeicherte Einträge,
* oder informiert über leeres Log.

---

### Tastensteuerung

* **kurz drücken** – Modus verlassen,
* **lang drücken** – Geschwindigkeit einstellen.

---

### Nach dem Verlassen

* aktuelle Daten werden gespeichert,
* Bildschirm wird aktualisiert,
* Rückkehr zum Menü.

---

### Zusammenfassung

Der **KEYER-Modus** bietet:

* manuelles Senden von Morsecode,
* Betrieb mit Transceiver (TRX),
* vollständige QSO-Unterstützung,
* Live-Textanzeige,
* Makros,
* Echtzeit-Geschwindigkeitsregelung,
* Logging der Übertragung.




