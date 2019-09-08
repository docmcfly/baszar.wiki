# ﻿Basar-Kassen-System 

## In Betriebnahme 

Um das Kassensystem zu nutzen, wird der Raspberry mit der SD-Karte und dem WLAN-Stick so wie dem USB-Ladegerät benötigt. Die Eingaben werden über die eigenen Computer (Laptops, Tablets o.ä.) getätigt. 

Zu erst wird der Raspberry in Betrieb genommen. Er stellt das Kassensystem den Eingabe-Computern bereit. 

## Der Raspberry

Der W-LAN-Stick (unauffälliger kleiner Stecker in der oberen USB-Buchse) und SD-Card (blaue Steckkarte, Kontakte nach oben) muss eingesetzt sein. Dann das Micro-USB-Ladekabel (Neben der SD-Karte) an den Raspberry stecken. Zum Schluss den Netzstecker des Ladegeräts in die Steckdose. 

Der Raspberry blinkt auf der Platine rot und grün. 

Rot:  Er ist mit ausreichend Energie versorgt. 
Grün: Der Raspberry "arbeitet": Er liest oder schreibt auf der SD-Karte.

Blau: Der WLAN-Stick ist aktiv. 

Der WLAN-Stick ist NICHT dafür eingerichtet, um damit in ein W-LAN (ins Internet) zu kommen. Der WLAN-Stick erzeugt ein eigenes WLAN. Die SSID des WLANs lautet "Basar". 

Das Passwort des WLANs ist "keineKinder".

_Hinweis_: Das Kassensystem sollte nur von erfahrenen Technikern ins Internet gebracht werden. Bspw. um Updates einzuspielen. Für den Internetzugang kann die Netzwerk-Buchse verwendet werden. Der Zugang erfolgt über ssh: 

Nutzername: 
Passwort:   

**_WICHTIG_**: Man beachte, dass das Kassenssystem sensible Daten beinhaltet, diese sollten niemals ins Internet gelangen.

_Hinweis_: Der Start des Kassensystems kann bis zu 10 Miunten dauern. (Wenn der Raspberry die Integrität der SD-Karte prüft. Diese Prüfung findet nach einer festgelegten Anzahl an Starts des Raspberry statt. 

Erst wenn der WLAN-Stick blau blinkt kann man sich mit dem Raspberry verbinden. Es ist ratsam noch 1-2 Minuten zu warten. 


## Der Eingabe-Computer

Die Eingabe ist Betriebssystem unabhängig. Folgende Anforderungen werden an den Eingabe-Computer gestellt: 

1. Er muss WLAN-fähig sein. 
2. Er muss einen Webbrowser haben (Chrome, Firefox, Safari, etc.) 
(3. er sollte Virenfrei sein ;-)

Zuerst muss man sich mit dem Basar-WLAN verbinden. Wählen Sie das WLAN "Basar" aus und verwenden sie das Passwort "******". 

Wenn Sie mit dem Kassensystem verbunden sind, hat ihr Eingabe-Computer KEIN Internet. Das ist aus Sicherheitsgründen auch so gewollt. 

Öffnen Sie ihren Webbrowser (bspw. Chrome, Firefox, Safari...). 

_Hinweis_: Wundern Sie sich nicht, dass die üblichen Webseiten (bspw. google.de) nicht funktionieren. 

Geben Sie in die Adresszeile des Browsers: 

http://basar.local/ 

ein. 


## Das Kassensystem

Sie sehen nun die Anmeldeseite des Kassensystems.

Anmeldung als Admin: 
Als Admin kann man den aktuellen Basar anlegen. Die "alten" Basare werden erhalten. Aber alle Buchungen werden immer nur in dem aktuellen Basar gebucht. Buchungen können NUR über die Kassen eingegeben werden. 

Der Admin kann auch die Basar-Auswertungen einsehen. Es ist möglich die Daten nach Kassen und Verkäufern auszuwerten. 

Der Admin kann auch ein Backup des bestehenden Kassensystems durchführen.

Anmeldung als Kasse: 
Meldet man sich als Kasse an, kann man nur Buchungen durchführen. 

**_WICHTIG_**: Nach einer Buchung ist keine Korrektur mehr möglich. Prüfen Sie immer alle Angaben bevor Sie die Postionen buchen. Dann kann man einzelne Positionen entfernen und neue hinzufügen. 

_Hinweis_: Sollte doch mal ein Fehler nach einer Buchung passiert sein, so sollte die Buchungsnummer und der Fehlbetrag notiert werden, um spätere Unstimmigkeiten in der Kassen nach zu vollziehen zu können. 

_Hinweis_: Es empfiehlt sich für unterschiedliche Phasen,Teams und Eingabe-Computer auch unterschiedliche Kassenanmeldungen zu verwenden. 


