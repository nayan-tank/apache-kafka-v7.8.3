# Kafka Docker Compose Setup

This project provides a Docker Compose configuration to deploy Apache Kafka along with Zookeeper. Follow the instructions below to set up and run the services.

## Prerequisites

- Docker installed on your machine
- Docker Compose installed

## Getting Started

1. **Clone the repository** (if applicable):
   ```bash
   git clone <repository-url>
   cd kafka-docker-compose
   ```

2. **Start the services**:
   Run the following command to start Kafka and Zookeeper:
   ```bash
   docker-compose up -d
   ```

3. **Verify the services**:
   You can check if the services are running by executing:
   ```bash
   docker-compose ps
   ```

4. **Access Kafka**:
   Kafka will be accessible on `localhost:9092`. You can use any Kafka client to connect to it.

## Stopping the Services

To stop the running services, use:
```bash
docker-compose down
```

## Configuration

The `docker-compose.yaml` file contains the configuration for Kafka and Zookeeper. You can modify it to suit your needs, such as changing the Kafka broker ID, adjusting memory limits, or configuring additional topics.

## Troubleshooting

- Ensure that Docker is running.
- Check the logs for any errors:
  ```bash
  docker-compose logs
  ```



## Install confluent-kafka dependency
`pip3 install confluent-kafka`

## Validate that the topic was created in kafka container
`docker exec -it kafka kafka-topics --list --bootstrap-server localhost:9092`

## Describe that topic and see its partitions
`docker exec -it kafka kafka-topics --bootstrap-server localhost:9092 --describe --topic new_orders`

## View all events in a topic
`docker exec -it kafka kafka-console-consumer --bootstrap-server localhost:9092 --topic orders --from-beginning`

