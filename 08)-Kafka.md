For the purposes of this demo we'll run Kafka in Docker but we may want to use the client tools to set things up.  On Mac we can install Kafka with ```brew install kafka``` and on Windows we can download and extract the tar file from [here](https://kafka.apache.org/downloads), then add the location of the Kafka .bat files (i.e. C:\Users\myname\kafka\bin\Windows) to your Windows Path environment variable.

There's a docker compose file in the kafka folder that we can use to launch our local instance of kafka, which will configure a single replica with 10 partitions.
```
(cd kafka; docker-compose up --detach; cd ..)
```
Once launched you can confirm the containers are up and running with docker ps. Then we can create our topics and you can investigate your Kafka cluster at http://localhost:8088/

For the workflow we want to start by pushing requests onto a single topic that is used to kick off data pre-processing to vectorize the input and train a model.
```
kafka-topics --bootstrap-server localhost:9092 --create --topic property-updates
```
After the topic is created you can describe the topic to confirm the configuration information
```
kafka-topics --bootstrap-server localhost:9092 --describe --topic property-updates
```

[<Back](https://github.com/roachlong/sample-similarity-search/wiki/07\)-Docker) <div align="right">[Next>](https://github.com/roachlong/sample-similarity-search/wiki/09\)-Cockroach)</div>