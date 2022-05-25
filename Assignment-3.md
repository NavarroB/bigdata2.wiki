#  Streaming

In dieser Aufgabe geht es um die Verarbeitung und Auswertung von Datenströmen. Es gibt einen theoretischen Teil (Aufgabe 1) und zwei praktische Teile (Aufgabe 2 und Aufgabe 3). 

## Ziel: 
- Umgang mit Streaming Systemen
- Erstellen und Transformation eines DStreams
- Anwendung von Window Funktionen / Join Operationen
- Anwendung von Kafka

## Aufgabe 1: Paper Review
Erstellen Sie das folgende Paper ein Review Log. Die Review Log Datei dazu finden Sie im Moodle. 
- [Kafka: a Distributed Messaging System for Log Processing](https://notes.stephenholiday.com/Kafka.pdf)

## Aufgabe 2: Twitter Streams
Erstellen Sie einen Twitter Stream mit Hilfe der API Spark Structured Streaming. Als Grundlage können Sie dafür Jupyter Notebook TwitterAnalyse aus dem Moodle verwenden. Dort werden die einzelnen Aufgaben auch erläutert. 

Wenn Sie mit Ihrem eigenen Twitter Account arbeiten möchten, müssen Sie einen Developer Account beantragen: 
- [Developer Account](https://developer.twitter.com/en/portal/dashboard)
- Zusätzlich müssen Sie im Notebook das Skript, mit dem die CSV Daten in den Ordner `dir` geschrieben werden, austauschen. Eine Anleitung dazu wird noch zur Verfügung gestellt. 

## Aufgabe 3: Kafka
Bearbeiten Sie das folgende [Creating a streaming data pipeline with Apache Kafka](https://google.qwiklabs.com/focuses/11809?parent=catalog). 
Stellen Sie als Ergebnis einen Screenshot mit Session Completed und Ihrer Session ID in das Moodle. 

Hinweis: Das QWikLab ist Teil einer größeren Serie über Kafka. Wenn Sie **möchten**, können Sie auch den zweiten Teil bearbeiten, [Confluent: Clickstream Data Analysis Pipeline Using ksqlDB](https://google.qwiklabs.com/focuses/12964?parent=catalog). Dieses Lab enthält allerdings die Tools, die Sie noch nicht kennen (Docker, ksqlDB, ElasticSearch, und Grafana). 