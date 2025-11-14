# Umfrage-Internetaufenthalt
Wie viel Stunden verbringen Sie am Tag im Internet?

Umfrage: Internetnutzung pro Tag

Dieses Projekt wertet die Ergebnisse einer Umfrage von 75 Personen aus, die gefragt wurden:

Wie viele Stunden verbringen Sie am Tag im Internet?


Funktionen des Programms

1.  CSV-Datei einlesen
    -Import der Umfrageergebnisse aus einer CSV-Datei (Umfrage.csv).
2.  Umrechnung der Absolutwerte in Prozentangaben
    -Mit einer selbst definierten Funktion werden die Häufigkeiten in Prozentwerte umgerechnet.
3.  Darstellung der Ergebnisse in einem Diagramm (Visualisierung)
    -Mithilfe von matplotlib wird ein Balkendiagramm erzeugt, das die Umfrageergebnisse visualisiert.
4.  Abfrage einer Benutzereingabe zur eigenen Internetnutzung
    -Der Nutzer wird gefragt: „Wie viele Stunden verbringen Sie am Tag im Internet?"
5.  Ausgabe einer Bewertung basierend auf if-/else-Anweisungen
    -Die Eingabe wird ausgewertet und mit einer passenden Rückmeldung ausgegeben.

Voraussetzungen

- Python 3.x

- Installierte Bibliotheken:

  matplotlib 
    

Nutzung

1.  CSV-Datei mit den Umfrageergebnissen vorbereiten (z.B.umfrage.csv).
    Die CSV-Datei (Umfrage.csv) muss wie folgt aufgebaut sein:

Anzahl Personen,Stunden
0,gar nicht
5,unter 1 
9,1
7,1 bis 2
16,1
12,2
26,ueber 2 

Spalte 1: Anzahl Personen (Absolutwerte)
Spalte 2: Stunden im Internet



2.  Python-Skript starten:

    python Projekt_umfrage.py
   

3.  Diagramm und Auswertung werden ausgegeben.

    Beispielablauf:

1.  Das Skript liest die Datei Umfrage.csv ein.

2.  Die Absolutwerte werden in Prozentangaben umgerechnet.

3.  Es erscheint ein Balkendiagramm mit den Ergebnissen.

4.  Danach erfolgt die Abfrage:

    Wie viel Stunden verbringen Sie im Internet?

5.  Je nach Eingabe erfolgt eine Rückmeldung, z.B.:

    -   0 Stunden  	      → "Wow! Sie können sich aber beherrschen!"
    -   1 >= Stunde 	      → "Toll! Das ist ideal!"
    -   2 >= bis >= 1 Stunden → "Super! Aber es geht auch weniger!"
    -   2 <= Stunden 	      → "Alarm! Das ist viel zu lange!"
    -   sonstige Eingabe      → "falsche Eingabe, bitte erneut eingeben"



Autor

- Aysel Aydogan
- Version: 1.0
- Lizenz: MIT


------------------------------------------------------------------------

© 2025 -- Projekt zur Auswertung einer Umfrage über Internetnutzung
