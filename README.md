# Confluent Kafka HTTP Source demo

This public repository provides a static JSON document you can use to test a Confluent HTTP Source connector.

## Endpoint

```text
https://raw.githubusercontent.com/bshantherishenoy/confluent-kafka-http-source/main/data/event.json
```

In the connector configuration, use that URL in its HTTP endpoint/URL setting. The exact setting name depends on the Confluent connector version. Configure the connector's output topic and JSON data format as required by your deployment.

Verify the endpoint:

```sh
curl -fsS https://raw.githubusercontent.com/bshantherishenoy/confluent-kafka-http-source/main/data/event.json
```

## Important

This is a static test payload, not a running API or continuously changing event stream. A polling connector will fetch the same payload repeatedly, so it may produce duplicate records. Edit `data/event.json` to change the example. For a live source, deploy an API/service or use a connector that reads from your actual system.
