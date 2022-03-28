Jedes Datenobjekt einer größeren Sammlung bzw. Datenbank braucht einen eindeutigen Identifier. Im einfachsten Fall ist dies eine fortlaufende Nummer, die das Datenbankbetriebssystem automatisch erzeugt. Das funktioniert perfekt, solange man sich in nur einer Datenbank bewegt. Ein Export in eine andere Datenbank führt dann mit einer gewissen Wahrscheinlichkeit zu einer Kollision mit einer bereits existierenden Objekt-ID. Auch ein Backup und späteres Merge könnte bereits zu Problemen führen. Diese ID taugt also nur für die datenbankinterne Verlinkung der Objekte und sollte nicht transparent sein.

Die ID der Aufgabe wird nicht nur in der Datenbank verwendet. Sämtliche Objekte, die als Dateien zur Aufgabe gehören (z. B. Audio-Sequenzen, Bilder) haben die ID im Dateinamen. Tabellarische Aufstellungen, die den Beteiligten z. B. einen Überblick über den Stand der Nutzungsrechte verschaffen, nutzen die ID in einer Spalte als Zuordnung. Die mündliche Kommunikation läuft oft über die ID.

## Zeichenvorrat
Das Vergeben einer ID ist ein bewährtes Prinzip in der Datenverarbeitung. Daher gibt es Regeln, die dafür verwendeten Zeichen zu begrenzen. Wir folgen hier den Vorgaben der XML-Spezifikation für [NCName](http://www.w3.org/TR/xml-names11/#NT-NCName). Die ID sollte also mit einem Buchstaben beginnen und kann dann Buchstaben und Ziffern sowie einige Sonderzeichen enthalten.

## Automatisch generierte UID
Alle höheren Programmiersprachen können über Zufallsgeneratoren und mit einem millisekundengenauen Zeitstempel eine ID erzeugen, die im bekannten Universum eindeutig ist. Diese generierte ID ist aber mindestens 32 Zeichen lang: Für maschinelle Datenprozesse mag das funktionieren, aber die beteiligten Personen können sich schlecht über die Aufgabe `02173538-a62d-4c53-9c63-076e6b2cf34b` unterhalten.

## Sprechende ID
Besser ist es, einen Präfix einzuführen und dann eine fortlaufende Nummer. Dieses Verfahren arbeitet so ähnlich wie der Namensraum: `IQB-M30445` könnte z. B. eine Aufgabe des IQB für Mathematik kennzeichnen. Damit kann man recht effektiv Dopplungen ausschließen, weil die fortlaufende Nummerierung nur innerhalb der Bearbeitungsteams gesichert werden muss.

Man könnte auch andere Informationen in die ID stecken, z. B. die Leitidee bzw. Kompetenz, für die diese Aufgabe entwickelt wurde. Dann kann eine einfache Sortierung nach ID die Subdomäne gruppieren. Das hat allerdings den Nachteil, dass eine spätere Leitidee-Änderung zu einer Änderung der ID führen muss, was für das Management der Aufgaben sehr nachteilig ist.

## Verwendung für Variablen
Es hat sich bewährt, die Aufgaben-ID als Präfix für die Benennung der Variablen zu verwenden. Wenn also in einer Aufgabe `M30445` zwei Variablen die Antworten der Testpersonen speichern, dann könnten diese mit `M30445a` und `M30445b` benannt werden. Das erleichtert die spätere Zuordnung z. B. wenn man bei der Datenauswertung auf Unregelmäßigkeiten stößt und sich den Aufgabentext anschauen möchte.

## Persistente ID
Sollen Aufgaben über längere Zeit veröffentlicht werden, dann benötigt man persistente IDs. Man kann dann Aufgaben in Publikationen verwenden und einen eindeutigen langfristig gesicherten Link einfügen. Für diesen Anwendungsfall bieten sich zwei bewährte Systeme an: [DOI](https://www.doi.org/) und [w3id](https://w3id.org/). Beispielsweise gewährleistet das Forschungsdatenzentrum am IQB über folgende DOI langfristig den Zugriff auf Daten einer Studie: [10.5159/IQB_SEIKA-NRW_v1](https://www.doi.org/10.5159/IQB_SEIKA-NRW_v1).