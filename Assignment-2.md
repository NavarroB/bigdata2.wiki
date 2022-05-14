#  Spark

In dieser Aufgabe geht es um die Verarbeitung und Auswertung von Daten mit Spark. Es gibt einen theoretischen Teil (Aufgabe 1) und zwei praktische Teile (Aufgabe 2 und Aufgabe 3). 

## Ziel: 
- Wissen über RDD als Basis-Datenstruktur in Spark vertiefen
- Spark Session anlegen, Datendatei einlesen und verarbeiten 
- Maschine Learning Pipeline aufbauen (Clustering) 

## Aufgabe 1: Paper Review
Erstellen Sie das folgende Paper ein Review Log. Die Review Log Datei dazu finden Sie im Moodle. 
- [Resilient Distributed Datasets: A Fault-Tolerant Abstraction for
In-Memory Cluster Computing](https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final138.pdf)

## Aufgabe 2: Log File Analyse
Analysieren Sie ein Log File mit Hilfe von Spark. Die zugehörige Datei (nasa_aug95.csv) finden Sie im Moodle. Die Bearbeitung können Sie entweder lokal auf Ihrem Rechner oder mit Colab vornehmen. Als Grundlage können Sie das Jupyter Notebook NASA_Lab2 aus dem Moodle verwenden. Dort werden die einzelnen Aufgaben auch erläutert. 

## Aufgabe 3: Text Klassifikation des BBC Datensatzes 
(Vorstellung der Aufgabe erfolgt am 02.05.2022, Bearbeitung im Praktikum am 05.05.2022) Sie erhalten ein Notebook, indem der Datensatz schon eingelesen wird. Sie sollen daraus dann: 
- Restliche Vorverarbeitung (Stoppwortentfernung, Lower Case, Konvertierung in Feature - Label Format) übernehmen
- einen Test- und Trainingsdatensatz erstellen
- zwei Textklassifikationsalgorithmen aussuchen und diese zur Klassifikation verwenden
- mittels gängiger Evaluationsmaße evaluieren
Das Notebook dazu finden Sie in der Aufgabenstellung in Moodle unter BBC_News_Aufgabe2.ipynb