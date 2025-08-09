# Transaction Fraud Project

This project uses Kafka Streams to address real-time fraud detection in a banking environment.

Kafka Streams is a client library that allows creating applications where input and output data are managed through Kafka clusters. This solution combines the ease of implementing applications in languages like Java with the advantages of Kafka.

For more details about Kafka Streams and the processor API, you can check the documentation at the following link: https://kafka.apache.org/documentation/streams/developer-guide/dsl-api.html.

## Requirements

- Docker (to build the associated infrastructure)
- JDK 17+

## How is this repository structured?

In this repository you will find these folders:

- **apps**: Contains two Spring Boot applications
  - **ms-spring-kafka-monitor-prevention:** This application exposes a REST API to help us publish banking movements/transactions to Kafka
  - **ms-spring-kafka-streams-monitor-prevention:** Kafka Streams application (Processor API) that examines the movement flow and fraud detection with some established topologies.
- **docker-compose**: Contains the *docker-compose.yml* file to set up the Kafka platform. The platform consists of:
  - Zookeeper
  - Kafka Cluster 1
  - Kafka Cluster 2
  - kafka-ui (Tool to visualize clusters, topics, partitions, etc.)
  - init-kafka (Initial commands for topic creation)
- **demo**: This folder contains the necessary scripts to run the demonstration
  - *init.sh*: This script creates the images of the 2 applications and deploys them with Docker.
  - *producerTransaction.sh*: This script calls the REST API *ms-spring-kafka-monitor-prevention*, publishing multiple transactions to Kafka and fraud detection can be performed in the *ms-spring-kafka-streams-monitor-prevention* application.
  - *stop.sh*: This script destroys the components in *docker-compose.yml*.

## Executing the demo

Running the demonstration is very easy. As we have seen in the previous section, there are some scripts that will help us execute all the necessary tasks.

The first step is to go to the demo folder because all scripts will be executed from there:
```bash
cd demo
```

Once in the demo folder, we must execute the script creating and initializing the environment. To do this, simply type (bash terminal):
```bash
sh init.sh
```

When the script finishes, you will see something like this:

### 1. Success create image of ms-spring-kafka-monitor-prevention

The script will build and create the Docker image for the first microservice with Maven Spring Boot build output.

### 2. Success create image of ms-spring-kafka-streams-monitor-prevention

The script will build and create the Docker image for the Kafka Streams microservice with Maven Spring Boot build output.

### 3. Success create Components of docker-compose.yml

```
[+] Running 8/8
 ✔ Network bank-fraudtransaction-project_default         Created                                                           0.1s 
 ✔ Container zookeeper                                   Healthy                                                           1.3s 
 ✔ Container kafka1                                      Healthy                                                           0.2s 
 ✔ Container kafka2                                      Started                                                           0.2s 
 ✔ Container kafka-ui                                    Started                                                           0.3s 
 ✔ Container ms-spring-kafka-streams-monitor-prevention  Started                                                           0.3s 
 ✔ Container ms-spring-kafka-monitor-prevention          Started                                                           0.3s 
 ✔ Container init                                        Started                                                           0.3s 

Waiting for platform to be ready....
4. Now you can execute the next script to send Transaction automatically to the broker kafka
To execute the script:
Generating Transactions.....
```

Now, the environment is up and running. So, the next step is to generate multiple transactions to detect fraud cases:

```bash
sh producerTransaction.sh
```

Once the movements are published, the script will show the following links:

### Kafka UI
```
-------------------------------
Transactions topic: http://localhost:8080/ui/clusters/localhost/all-topics/input-monitor-trx-stream-topic/messages
Fraud Transactions topic: http://localhost:8080/ui/clusters/localhost/all-topics/output-monitor-trx-stream-topic/messages
-------------------------------
```

Now, if we go to the first link (Kafka UI - Transactions topic), we will verify that several movements have been published to the ***input-monitor-trx-stream-topic*** topic to use them as data to test our fraud detector.

And, if we go to the second link (Kafka UI - Fraud Transactions topic), we will verify that some fraud cases have been detected and published to the **output-monitor-trx-stream-topic** topic.

## How to destroy the environment

Finally, to destroy the environment we simply need to execute the following script:

```bash
sh ../demo/stop.sh
```

## Project Architecture

This project implements a real-time fraud detection system using:

- **Kafka Streams**: For stream processing and fraud detection logic
- **Spring Boot**: For microservices development
- **Docker**: For containerization and orchestration
- **Kafka UI**: For monitoring topics and messages
- **Zookeeper**: For Kafka cluster coordination

## Topics

- **input-monitor-trx-stream-topic**: Receives banking transactions
- **output-monitor-trx-stream-topic**: Contains detected fraudulent transactions