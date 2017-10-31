# Git
* Commits immer mit sinnvoller Bezeichnung.

***

# Quellcode

## Allgemein
* Kommentare auf deutsch
* Kommentare möglichst genau und verständlichen formulieren
* Alle tslint-Fehler beheben

## TypeScript

### Variablen & Konstanten
* Bezeichnungen von Variablen & Konstanten in Englisch _(`length` statt `laenge`)_
* Konstanten großschreiben _(`LENGTH` statt `length`)_
* mehrere Wörter in einer Konstante mit Unterstrich trennen _(`MAX_LENGTH` statt `MAXLENGTH`)_
* Variablen mit Kleinbuchstaben beginnen _(`variable` statt `Variable`)_
* Camelcase bei Variablen verwenden _(`myVariableName` statt `myvariablename`)_
* alle Variablen typisieren und nicht `any` verwenden _(`private variableName: string;` statt `private variableName;` oder `private variableName: any;`)_
* jede Methode zur Dokumentation mit einem Blockkommentar versehen:
```
/**
 * Kurze Beschreibung der Methode
 * 
 * @param {typ} nameOfVariable Wozu ist die Variable?
 * @param ...
 * 
 * @returns {typ} Was genau wird zurückgegeben?
 */
```

### Methoden
* Bezeichnungen von Methoden in Englisch _(`method` statt `methode`)_
* Methoden mit Kleinbuchstaben beginnen _(`method` statt `Method`)_
* Camelcase bei Methoden verwenden _(`myFirstMethod` statt `myfirstmethod`)_
* selbsterklärende Methodennamen verwenden _(`convertStringToInt` statt `methodOne`)_

### Klassen
* Bezeichnungen von Klassen in Englisch _(`class` statt `klasse`)_
* Klassen mit Großbuchstaben beginnen _(`Class` statt `class`)_
* Camelcase bei Klassen verwenden _(`MyFirstClass` statt `Myfirstclass`)_
* verständliche Klassennamen verwenden, keine Verben in Klassennamen _(`HomePageController` statt `ClassDoesSomething`)_
* Klassen- bzw. Objektvariablen immer als private deklararieren und (falls Zugriff von außen benötigt) Getter- und Setter-Methoden erstellen
* jede Klasse zur Dokumentation mit einem Blockkommentar versehen:

```
/**
 * @author Name des Autors
 *
 * Kurze Klasseninfo/-überschrift
 *
 * Falls nötig detaillierte Beschreibung, was die Klasse macht.
 */
```

### Lazy Loading
Wir verwenden Lazy Loading, d.h. eine Page muss nicht importiert und dem NavigationController übergeben werden. Stattdessen reicht es aus, den Page Namen als String zu übergeben.

Richtig:
```
this.navCtrl.push('ExamplePage');
```

Falsch:
```
import { ExamplePage } from 'pages/example-page';

this.navCtrl.push(ExamplePage);
```