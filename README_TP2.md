 # TP2 – Apache Spark (Batch & Streaming)

## Objectif
Réalisation d’un traitement Big Data avec Apache Spark en mode Batch
et en mode Streaming.

---

## Partie 1 : Spark Batch (WordCount)

- Projet : wordcount-spark
- Classe : WordCountTask.java
- Package : spark.batch.tp21

Le programme lit un fichier texte depuis HDFS, calcule le nombre
d’occurrences de chaque mot et écrit le résultat dans HDFS.

### Exécution
- Mode local : OK
- Mode cluster YARN : OK

### Résultats
Les dossiers suivants ont été générés :
- output-spark/_SUCCESS
- output-spark2/_SUCCESS

Le job s’est terminé avec l’état SUCCEEDED.

---

## Partie 2 : Spark Streaming (Structured Streaming)

- Projet : stream
- Classe : Stream.java
- Package : spark.streaming.tp22

Le programme utilise Spark Structured Streaming pour lire des données
en temps réel depuis un socket (port 9999) et calculer le nombre
d’occurrences des mots.

### Outils
- Docker
- Hadoop Cluster
- Netcat (nc)

### Exécution
- Lancement du socket :
  nc -lk 9999

- Lancement du streaming :
  spark-submit --class spark.streaming.tp22.Stream --master local stream-1.jar

### Résultats
Les résultats sont affichés sous forme de micro-batches :

Batch:
- hello : 2
- bigdata : 1
- spark : 1
- hadoop : 1

---

## Conclusion
Les traitements Batch et Streaming ont été réalisés avec succès.
Apache Spark fonctionne correctement dans les deux modes.