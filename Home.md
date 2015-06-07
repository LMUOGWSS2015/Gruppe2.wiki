# Open Games Workshop Gruppe 2

##  1. Game Design Overview

### a. Kernidee und Keyfeatures

Der Kern der Spielidee stellt das Fliegen einer (bewaffneten) Drohne bzw. Quadcopter in einer offenen 3D-Welt dar. Das Spiel bietet je nach Modus (Single- oder Multiplayer) verschiedene Drohnentypen, Spielwelten (Maps) und Missionen an.

Ein Überblick der Keyfeatures:
* Steuern verschiedener Drohnen
* verschiedene Spielewelten (Maps)
* Single- und Multiplayer mit verschiedenen Missionen


Kernidee des Spiels beinhaltet die Steuerung einer Drohne durch den Computerspieler und das Eliminieren von Feinden oder Zielen. Dabei muss der Spieler Gegenstände aufnehmen und diese zur Zerstörung der Feinde einsetzen. Der Computerspieler befindet sich in einer von Menschen verlassenen Großstadt. Lediglich die zurückgebliebene Technologie, Architektur und Urbanität lässt Rückschlüsse auf die frühere Existenz von Menschen zu.

### Genre und Zielgruppe
Das Spiel kann mehreren Genretypen zugeordnet werden und lässt sich beispielsweise in den Bereich der 3rd-Person-Shooter oder Arcade-Renn- bzw. Geschicklichkeitsspiele einordnen. Durch das Genreübergreifende Projekt kann eine größere Zielgruppe erreicht werden - in erster Linie junge männliche Erwachsene, die in ihrer Freizeit gerne actionreiche Games spielen. Durch die Drohnensteuerung und die Tatsache, dass sich das Spiel ausschließlich in der Luft abspielt, lässt sich die Zielgruppe aber auch auf luftfahrt- und technologiebegeisterte Personen ausweiten.

## 2. Detailed Design

### a. Regelwerk
Die unterschiedlichen Spielmodi unterstehen unterschiedlichen Regelwerken, die in diesem Abschnitt kurz zusammengefasst werden.

Singleplayer mit seinen Spielmodi

* Punkte sammeln: Der Spieler steuert die Drohne frei in der Welt, auf der verstreut immer wieder ein Objekt auftaucht, das entweder eingesammelt werden muss oder abgeschossen werden kann. Sammelt der Spieler ein Objekt, erhält er einen Punkt und ein neues Objekt taucht auf der Map auf. Der Spieler hat drei Minuten Zeit, so viele Punkte wie möglich zu sammeln. Dabei wird wieder eine Bestenliste geführt.

* Gegenstände suchen (optional - falls zeitlich möglich): Dieser Spielmodus ähnelt dem Modus “Punkte sammeln”, jedoch ist die Map dunkel und der Spieler kann mit seinem Fadenkreuz einen Suchscheinwerfer, der an der Drohne montiert ist, steuern. Damit sollen Gegenstände gesucht und eingesammelt werden. Wieder hat der Spieler drei Minuten Zeit, um Punkte zu sammeln. Es wird wiederum eine Bestenliste geführt.

* Pakete ausliefern (optional - falls zeitlich möglich): Der Spieler steuert die Drohne unter der ein Paket befestigt ist, welches an einer bestimmten Stelle auf der Map abgelegt werden muss. Hebt der Spieler ab, startet ein Timer, der die Zeit der Auslieferung stoppt. Es wird eine globale Bestenliste geführt, die die schnellsten 10 Auslieferungszeiten listet. Die Bestenliste ist über das Hauptmenü erreichbar.

* Zeit-Rennen (optional - falls zeitlich möglich): Der Spieler besitzt in diesem Modus ein Zeitkonto auf dem zu Beginn 30 Sekunden stehen. Startet das Spiel wird die Uhr runtergezählt. Der Spieler muss durch ein auf der Karte angezeigtes Tor fliegen, um sein Zeitkonto aufzufüllen. Steht die Uhr auf 0 ist das Spiel vorbei. Entscheidend ist die Distanz, die der Spieler dann zurückgelegt hat.


Multiplayer mit seinen Spielmodi (optional - falls möglich)

* 1on1 mit gegenseitigem Abschießen: Ziel bei diesem Spiel ist es, die Lebensenergie des Gegenspielers auf 0 zu schießen.

* Rennen: Rundenbasiertes Rennen auf abgestecktem Rennkurs.

* Zielschießen: Siehe Singleplayer “Punkte sammeln”. Wer am Ende von 3 Minuten mehr Punkte hat, gewinnt.

### b. Mechaniken der Spielidee
Die Kernmechanik des Spiels stellt das Fliegen der Drohne und das Abfeuern der Kanone dar. Dies geschieht über die Tastatur. Gezielt wird dabei über das Eyetracking. 

Eroberung der Stadt > Eliminieren von Feinden > Gegenstände sammeln und Feinde (damit) bekämpfen > Fliegen

## 3. Technical Design

### a. Eye-Tracking
Über das Eye-Tracking kann das Fadenkreuz / Suchscheinwerfer der Drohne gesteuert werden. Lediglich die Zielvorrichtung wird dabei über das Eye-Tracking bedient. Sämtliche anderen Interaktionsmöglichkeiten werden über die Tastatur behandelt.


### b. Interaktionsmöglichkeiten
Das Fliegen der Drohne und das Abfeuern der Kanone erfolgen über die Tastatur.

**Tastenbelegung:**

W: Neigung nach Vorn
A: Neigung nach Links
S: Neigung nach Hinten
D: Neigung nach Rechts

Pfeiltaste Oben: Hoch
Pfeiltaste Links: Drehung Links
Pfeiltaste Unten: Runter
Pfeiltaste Rechts: Drehung Rechts

Leertaste: Schießen

Eyetracking: Gegenstände aufnehmen

Programmiersprache: C#
 
Modellierungssoftware Blender, Entwicklungsumgebung Unity3D
 
Betriebssysteme: Windows

## 4. Ästhetik
### a. Spielwelt
Es werden verschiedene Maps angeboten, angepasst an den jeweiligen Spielmodus. Die Spielwelt stellt dabei immer eine 3D-Umgebung dar, in der man sich frei bewegen kann. Vorstellbare Maps wären bespielsweise Städte mit Hochhäusern, Wälder oder sehr offene Welten wie Wüstenlandschaften.

### b. Modellierte Objekte
Großes Augenmerk soll auf die verschiedenen Drohnentypen gelegt werden, die wiederum je nach Spielmodi variieren (Kriegsdrohne, Transportdrohne, Suchdrohne, Renndrohne …).

Auch die Spielewelten sollen nicht zu kurz kommen, mit Objekten befüllt und somit interessant gestaltet werden.

Das Spiel soll sich in einer dreidimensionalen Welt bewegen. Bezüglich der Ästhetik soll eine reale Welt modelliert werden, angelehnt an das Aussehen einer modernen, von Technik durchzogenen Großstadt. Die Spielwelt kann dabei durchaus Ähnlichkeit mit realen Städten unserer Zeit haben, hierbei könnte der Stadtteil Akhihabara in Toyko (Japan), auch bekannt als Electronic City, als Vorlage dienen. Dennoch ist eine überspitzte Darstellung wünschenswert, umso ein mögliches Zukunftszenario zu skizzieren und die Immersion beim Spieler zu steigern. Letztendlich soll eine kalte, hoch technisierte Welt dargestellt werden, die offenbar keinen Platz mehr für menschliches Leben bietet.

