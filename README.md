# Mostafa Tavassoli

**Backend engineer. I break Java systems on purpose, measure what they lose, and take the bugs upstream.**

I build backend services and APIs with Java, Kotlin, and C#/.NET. In open source, I turn failures into tests that other
engineers can run on their own machine.

[LinkedIn](https://www.linkedin.com/in/mostafa-tavassoli/) · [Website](https://mostafatavassoli.com) · [DEV](https://dev.to/mostavassoli)

## Projects

| Project | What it does |
|---|---|
| **[streamjack](https://github.com/mosTavassoli/streamjack)** | Stops your Kafka consumer in the middle of its work, restarts it, and shows which records were lost or processed twice |
| **[pgrace](https://github.com/mosTavassoli/pgrace)** | Runs the same Java operation many times at once against PostgreSQL, and checks whether the saved data breaks your business rules. On [Maven Central](https://central.sonatype.com/artifact/io.github.mostavassoli/pgrace) |
| **[Second Truck](https://github.com/mosTavassoli/second-truck)** | In progress: a simulated warehouse that tests each way to move workers before a person decides |

## Open-source work

- **Micronaut Kafka:** a failed record could be lost when the dead-letter topic was also down. [I wrote the fix](https://github.com/micronaut-projects/micronaut-kafka/pull/1450), released in 6.3.2.
- **Spring Kafka:** failed share-group acknowledgements were dropped silently. [I reported it](https://github.com/spring-projects/spring-kafka/issues/5012) and tested the fix on a real broker, released in 4.2.1.
- **SmallRye:** a later record never reached the handler after a slow one. [I reported it](https://github.com/smallrye/smallrye-reactive-messaging/issues/3636), and a maintainer confirmed it.

[All reports and fixes, with their status](REPORTS.md)

## Writing

- [The JPA stock race your Spring test can hide](https://foojay.io/today/jpa-stock-race-spring-tests/) (Foojay)
- [What happens when a 40-second LLM call outlives Kafka's 30-second lock](https://dev.to/mostavassoli/what-happens-when-a-40-second-llm-call-outlives-kafkas-30-second-lock-2ain)
- [How I proved a Kafka consumer replayed the same offset after a PostgreSQL commit](https://dev.to/mostavassoli/how-i-proved-a-kafka-consumer-replayed-the-same-offset-after-a-postgresql-commit-5cgo)

[More on DEV](https://dev.to/mostavassoli)
