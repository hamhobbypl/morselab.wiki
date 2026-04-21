# MorseLAB – Format plików treningowych (Embedded Text)

---

## 🇵🇱 Polski

### Opis formatu

MorseLAB wykorzystuje prosty, tekstowy format plików treningowych, który umożliwia definiowanie ćwiczeń bezpośrednio na karcie SD.

Format ten składa się z:

* nagłówków sekcji oznaczających literę,
* listy słów treningowych,
* oraz specjalnych znaczników określających przerwy czasowe.

### Struktura pliku

Przykład:

```text
@A A A
ALL[  ]ALL[  ]ALL
ANY[  ]ANY[  ]ANY
@B B B
BEE[  ]BEE[  ]BEE
```

### Zasady działania

1. **Nagłówki sekcji (`@A`, `@B`, `@C`...)**

   * Oznaczają grupę ćwiczeń dla danej litery
   * Są nadawane na początku sekcji (np. jako zapowiedź)

2. **Lista słów**

   * Każda linia zawiera jedno słowo treningowe
   * Słowa są powtarzane w celu utrwalenia

3. **Powtórzenia (np. `ALL[ ]ALL[ ]ALL`)**

   * To samo słowo jest nadawane wielokrotnie
   * Pozwala to ćwiczyć odbiór i zapamiętywanie

4. **Nawiasy kwadratowe `[ ]` – przerwy**

   * Określają pauzę między nadawanymi słowami
   * Liczba spacji wewnątrz nawiasu definiuje długość przerwy:

     * `[ ]` – krótka przerwa
     * `[  ]` – dłuższa przerwa
     * `[    ]` – jeszcze dłuższa przerwa

### Własne pliki użytkownika

Oprócz plików dostępnych na karcie SD (które można modyfikować), użytkownik może dodać własne zestawy treningowe.

Dostępnych jest **20 slotów użytkownika**:

* `/overlearn/UserFile_1.txt`
* `/overlearn/UserFile_2.txt`
* …
* `/overlearn/UserFile_20.txt`

Pliki te są dostępne w urządzeniu jako:

* `[33] User File 1`
* `[34] User File 2`
* …
* `[52] User File 20`

### Wskazówki

* Możesz tworzyć własne zestawy treningowe w opisanym formacie
* Zachowuj czytelność i spójność plików
* Eksperymentuj z długością przerw dla optymalnego treningu

---

## 🇬🇧 English

### Format description

MorseLAB uses a simple text-based training file format that allows defining exercises directly on the SD card.

The format consists of:

* section headers defining letters,
* lists of training words,
* and special markers for timing (pauses).

### File structure

Example:

```text
@A A A
ALL[  ]ALL[  ]ALL
ANY[  ]ANY[  ]ANY
@B B B
BEE[  ]BEE[  ]BEE
```

### How it works

1. **Section headers (`@A`, `@B`, `@C`, ...)**

   * Define a group of exercises for a given letter
   * Are transmitted at the beginning of the section

2. **Word list**

   * Each line contains one training word
   * Words are repeated for reinforcement

3. **Repetitions (e.g. `ALL[ ]ALL[ ]ALL`)**

   * The same word is transmitted multiple times
   * Helps improve recognition and memory

4. **Square brackets `[ ]` – pauses**

   * Define delays between transmitted words
   * The number of spaces determines pause length:

     * `[ ]` – short pause
     * `[  ]` – longer pause
     * `[    ]` – even longer pause

### User-defined files

In addition to the built-in SD card files (which can be modified), users can create their own training sets.

There are **20 user file slots** available:

* `/overlearn/UserFile_1.txt`
* `/overlearn/UserFile_2.txt`
* …
* `/overlearn/UserFile_20.txt`

These appear in the device menu as:

* `[33] User File 1`
* `[34] User File 2`
* …
* `[52] User File 20`

### Tips

* You can create custom training sets using this format
* Keep files consistent and readable
* Adjust pause lengths to suit your training style

---

## 🇩🇪 Deutsch

### Formatbeschreibung

MorseLAB verwendet ein einfaches textbasiertes Trainingsformat, mit dem Übungen direkt auf der SD-Karte definiert werden können.

Das Format besteht aus:

* Abschnittsüberschriften für Buchstaben,
* Wortlisten,
* sowie Markierungen für Pausen.

### Dateistruktur

Beispiel:

```text
@A A A
ALL[  ]ALL[  ]ALL
ANY[  ]ANY[  ]ANY
@B B B
BEE[  ]BEE[  ]BEE
```

### Funktionsweise

1. **Abschnittsüberschriften (`@A`, `@B`, `@C`, ...)**

   * Definieren Übungsgruppen für Buchstaben
   * Werden am Anfang gesendet

2. **Wortliste**

   * Jede Zeile enthält ein Trainingswort
   * Wörter werden mehrfach wiederholt

3. **Wiederholungen (z. B. `ALL[ ]ALL[ ]ALL`)**

   * Dasselbe Wort wird mehrfach übertragen
   * Unterstützt das Lernen

4. **Eckige Klammern `[ ]` – Pausen**

   * Definieren Pausen zwischen Wörtern
   * Anzahl der Leerzeichen bestimmt die Dauer:

     * `[ ]` – kurze Pause
     * `[  ]` – längere Pause
     * `[    ]` – noch längere Pause

### Benutzerdefinierte Dateien

Neben den vorhandenen Dateien auf der SD-Karte (die bearbeitet werden können) können Benutzer eigene Trainingsdateien hinzufügen.

Es stehen **20 Benutzer-Slots** zur Verfügung:

* `/overlearn/UserFile_1.txt`
* `/overlearn/UserFile_2.txt`
* …
* `/overlearn/UserFile_20.txt`

Diese erscheinen im Gerät als:

* `[33] User File 1`
* `[34] User File 2`
* …
* `[52] User File 20`

### Hinweise

* Eigene Trainingsdateien können im beschriebenen Format erstellt werden
* Auf konsistente Struktur achten
* Pausen individuell anpassen

---
