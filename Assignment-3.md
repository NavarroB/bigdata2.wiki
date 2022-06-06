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

**Alternative: **
Wenn Sie mit Ihrem eigenen Twitter Account arbeiten möchten, müssen Sie einen Developer 
Account beantragen:
- Erstellen einer App und eines Bearer Tokens. [Twitter Hilfe](https://developer.twitter.com/en/docs/tutorials/getting-started-with-the-account-activity-api)  (unter What you need to get started)
- Nutzen Sie dann das Notebook Assignment3_Twitter_BearerToken.ipynb und fügen Sie dort Ihr Bearer_Token ein. 
- Alternativ: 
    Sie können auch testweise folgendes Bearer_Token verwenden, allerdings geht hier nur eine Verbindung parallel: "AAAAAAAAAAAAAAAAAAAAAL1ucgEAAAAAwNzzuUEz9tAVLz9qarahaoyV8tI%3D6o72poFHBsuCROTBhzQnZWmD412OXSS6V2CxNVYQUB3bX6637p"



## Aufgabe 3: Kafka
Bearbeiten Sie das folgende [Creating a streaming data pipeline with Apache Kafka](https://google.qwiklabs.com/focuses/11809?parent=catalog). 
Stellen Sie als Ergebnis einen Screenshot mit Session Completed und Ihrer Session ID in das Moodle. 

Hinweis: Das QWikLab ist Teil einer größeren Serie über Kafka. Wenn Sie **möchten**, können Sie auch den zweiten Teil bearbeiten, [Confluent: Clickstream Data Analysis Pipeline Using ksqlDB](https://google.qwiklabs.com/focuses/12964?parent=catalog). Dieses Lab enthält allerdings die Tools, die Sie noch nicht kennen (Docker, ksqlDB, ElasticSearch, und Grafana). 