# $\text{-DIKO-}\sqrt{\text{REGGAE}}\text{-PREAMP-}$

[English version below](#english-version)

Dieses Repository zeigt die Entwicklung des Vorverstärkers von DIKO ELEKTROTECHNIK, vom ersten Prototyp bis zum aktuellen Stand.

## Ordnerstruktur

- `Blockschaltbild` – Blockschaltbilder des Vorverstärkers
- `Version 2` – Schaltpläne und Fertigungsdateien von Version 2
- `KiCad` – KiCad-Projektdateien von Version 3
- `Media` – Fotos und Videos vom Schaffensprozess
- `datenblatt` – Datenblätter der verwendeten Bauteile

## Version 1

Version 1 entstand im Rahmen meiner Bachelorarbeit. Schaltpläne und Fertigungsdateien der Platinen wurden mit Altium Designer erstellt. Das Besondere an dieser Version ist die analoge Frequenzweiche, die sich über Digitalpotentiometer einstellen lässt.

> [!WARNING]
> Version 1 ist fehlerhaft!

## Version 2

Version 2 baut auf den Erkenntnissen aus Version 1 auf und verwendet komplett neue Platinen. Die Digitalpotentiometer sind entfallen, da der Vorverstärker einfacher werden und der Fokus zunächst auf der analogen Schaltungstechnik liegen sollte. Zur Berechnung der Frequenzweiche wurden außerdem Jupyter-Notebooks eingesetzt, die sehr gute Ergebnisse geliefert haben. Die Dateien liegen im Ordner `Version 2`.

Bei den bisherigen Tests wurden schaltungstechnisch keine Fehler gefunden. Trotzdem weist Version 2 drei Schwachstellen auf.

- Das Platinenlayout ist nicht zufriedenstellend.
- Der Mikrofonvorverstärker verstärkt das Signal nicht ausreichend.
- Schalter, Buchsen und weitere Bauteile, die direkt auf der Platine bestückt werden könnten, müssen von Hand verdrahtet und gelötet werden. Das ist sehr zeitaufwendig und mühsam.

Aus diesen Gründen wird nun an Version 3 gearbeitet.

## Version 3

Version 3 teilt den Vorverstärker in einzelne Komponenten auf, die sich miteinander verbinden lassen. Die Projektdateien liegen im Ordner `KiCad`.

**Stand 2026-10-05**  
Den Anfang macht die Frequenzweiche, die sich auch eigenständig mit einem externen Mischpult nutzen lässt.

---

# English Version

This repository documents the development of the DIKO ELEKTROTECHNIK preamplifier, from the first prototype to the current state.

## Folder Structure

- `Blockschaltbild` – block diagrams of the preamplifier
- `Version 2` – schematics and manufacturing files of Version 2
- `KiCad` – KiCad project files of Version 3
- `Media` – photos and videos of the build process
- `datenblatt` – datasheets of the components used

## Version 1

Version 1 was developed as part of my bachelor's thesis. The schematics and PCB manufacturing files were created with Altium Designer. What makes this version special is that the analog crossover can be adjusted using digital potentiometers.

> [!WARNING]
> Version 1 is faulty!

## Version 2

Version 2 builds on the findings from Version 1 and comes with completely new PCBs. The digital potentiometers were removed to make the preamp simpler and to focus on the analog circuitry first. In addition, Jupyter Notebooks were used to calculate the crossover, with very good results. The files are located in the `Version 2` folder.

So far, testing has not revealed any circuit errors. However, Version 2 has three weak points.

- The PCB layout is not satisfactory.
- The microphone preamp does not amplify the signal sufficiently.
- Switches, jacks and other components that could be mounted directly on the PCB have to be wired and soldered by hand. This is very time-consuming and tedious.

For these reasons, work is now underway on Version 3.

## Version 3

Version 3 splits the preamp into individual components that can be connected to each other. The project files are located in the `KiCad` folder.

**Status 2026-10-05**  
The first step is the crossover, which can also be used on its own with an external mixing console.
