# Mostafa Tavassoli

**Backend engineer. I kill Kafka consumers on purpose, measure what they lose, and take the bugs upstream.**

I build backend services and APIs with Java, Kotlin, and C#/.NET. In open source, I turn failure scenarios into tests
other engineers can run on their own machine, with a real broker and a control case.

[LinkedIn](https://www.linkedin.com/in/mostafa-tavassoli/) · [DEV](https://dev.to/mostavassoli) · [MostafaTavassoli.com](https://mostafatavassoli.com)

## Featured: [streamjack](https://github.com/mosTavassoli/streamjack)

Checks what happens to Kafka records when consumers crash or dead-letter writes fail. One command starts disposable
Kafka and runs a bundled SmallRye or Spring Cloud Stream experiment with a control case. A SmallRye loss it found
became [#3655](https://github.com/smallrye/smallrye-reactive-messaging/issues/3655). You can also
[test your own consumer](https://github.com/mosTavassoli/streamjack/blob/main/docs/test-your-consumer.md).
[Studies](https://github.com/mosTavassoli/streamjack/blob/main/studies/README.md) cover crash recovery, share groups,
and AI agents reading Kafka events, null results included.

## Also active: [pgrace](https://github.com/mosTavassoli/pgrace)

Races real Java operations against PostgreSQL and checks whether the committed data breaks your business rules.
In one toy shop on PostgreSQL 17.9 (20 operations per trial), read-then-write broke the rules in 99/100 trials on Windows and 98/100 on a Linux GitHub runner.
The atomic update showed no violations in 100 trials on either machine. Neither version produced errors. A passing run doesn't prove the code is safe.
On [Maven Central](https://central.sonatype.com/artifact/io.github.mostavassoli/pgrace) as `io.github.mostavassoli:pgrace:0.2.0` (test scope, Java 21).

## Upstream

| Report | Problem | Issue | Fix |
|---|---|---|---|
| alf.io [#1561](https://github.com/alfio-event/alf.io/issues/1561) | A promo code limit can be exceeded when two multi-ticket reservations are paid at the same time | [![#1561](https://img.shields.io/github/issues/detail/state/alfio-event/alf.io/1561)](https://github.com/alfio-event/alf.io/issues/1561) | — |
| YAS [#1614](https://github.com/nashtech-garage/yas/issues/1614) | Concurrent service calls lose stock and coupon updates (probably not reached by its checkout today) | [![#1614](https://img.shields.io/github/issues/detail/state/nashtech-garage/yas/1614)](https://github.com/nashtech-garage/yas/issues/1614) | — |
| Spring Cloud Stream [#3373](https://github.com/spring-cloud/spring-cloud-stream/issues/3373) | A polled consumer commits the record when the DLQ send fails | [![#3373](https://img.shields.io/github/issues/detail/state/spring-cloud/spring-cloud-stream/3373)](https://github.com/spring-cloud/spring-cloud-stream/issues/3373) | Mine: [![#3374](https://img.shields.io/github/pulls/detail/state/spring-cloud/spring-cloud-stream/3374)](https://github.com/spring-cloud/spring-cloud-stream/pull/3374) |
| Spring Kafka [#5090](https://github.com/spring-projects/spring-kafka/issues/5090) | A share-group listener returning a `CompletableFuture` is acknowledged before the future completes | [![#5090](https://img.shields.io/github/issues/detail/state/spring-projects/spring-kafka/5090)](https://github.com/spring-projects/spring-kafka/issues/5090) | — |
| Micronaut Kafka [#1449](https://github.com/micronaut-projects/micronaut-kafka/issues/1449) | The offset is committed when the DLQ publish fails (reported by others) | [![#1449](https://img.shields.io/github/issues/detail/state/micronaut-projects/micronaut-kafka/1449)](https://github.com/micronaut-projects/micronaut-kafka/issues/1449) | Mine: [![#1450](https://img.shields.io/github/pulls/detail/state/micronaut-projects/micronaut-kafka/1450)](https://github.com/micronaut-projects/micronaut-kafka/pull/1450), released in [6.3.2](https://github.com/micronaut-projects/micronaut-kafka/releases/tag/v6.3.2) |
| Spring Kafka [#5027](https://github.com/spring-projects/spring-kafka/issues/5027) | An async `@KafkaListener` commits a failed record before redelivery or recovery | [![#5027](https://img.shields.io/github/issues/detail/state/spring-projects/spring-kafka/5027)](https://github.com/spring-projects/spring-kafka/issues/5027) | Verified: [![#5028](https://img.shields.io/github/pulls/detail/state/spring-projects/spring-kafka/5028)](https://github.com/spring-projects/spring-kafka/pull/5028) |
| SmallRye [#3655](https://github.com/smallrye/smallrye-reactive-messaging/issues/3655) | Delayed retry commits past an unfinished record | [![#3655](https://img.shields.io/github/issues/detail/state/smallrye/smallrye-reactive-messaging/3655)](https://github.com/smallrye/smallrye-reactive-messaging/issues/3655) | Verified: [![#3656](https://img.shields.io/github/pulls/detail/state/smallrye/smallrye-reactive-messaging/3656)](https://github.com/smallrye/smallrye-reactive-messaging/pull/3656) |
| Spring Kafka [#5012](https://github.com/spring-projects/spring-kafka/issues/5012) | The share consumer's sync commit drops acknowledgement failures silently | [![#5012](https://img.shields.io/github/issues/detail/state/spring-projects/spring-kafka/5012)](https://github.com/spring-projects/spring-kafka/issues/5012) | Verified: [![#5017](https://img.shields.io/github/pulls/detail/state/spring-projects/spring-kafka/5017)](https://github.com/spring-projects/spring-kafka/pull/5017) by karanratra, released in [4.2.1](https://github.com/spring-projects/spring-kafka/releases/tag/v4.2.1) |
| SmallRye [#3636](https://github.com/smallrye/smallrye-reactive-messaging/issues/3636) | Share-group lock renewal fails, and a later record never reaches the handler | [![#3636](https://img.shields.io/github/issues/detail/state/smallrye/smallrye-reactive-messaging/3636)](https://github.com/smallrye/smallrye-reactive-messaging/issues/3636) | — |
| Quarkus LangChain4j workshop | Model endpoint and name configurable for OpenAI-compatible providers | | Mine: [![#479](https://img.shields.io/github/pulls/detail/state/quarkusio/quarkus-workshop-langchain4j/479)](https://github.com/quarkusio/quarkus-workshop-langchain4j/pull/479) |

"Mine" is a fix I wrote. "Verified" is someone else's fix that I ran against my reproducer on a real broker.
I found the alf.io and YAS problems with pgrace by calling the service code directly, not through the full websites. No maintainer has confirmed them yet.
Badges show GitHub issue and PR states. Closed does not always mean fixed, and merged does not mean released.
[How I make and verify the Kafka reproducers, with numbers and maintainer status](https://github.com/mosTavassoli/streamjack/blob/main/docs/upstream.md).

## Writing

- [The JPA stock race your Spring test can hide](https://foojay.io/today/jpa-stock-race-spring-tests/) (Foojay)
- [One item in stock, many reservations: testing PostgreSQL race conditions in Java](https://dev.to/mostavassoli/one-item-in-stock-many-reservations-testing-postgresql-race-conditions-in-java-3pcm)
- [What happens when a 40-second LLM call outlives Kafka's 30-second lock](https://dev.to/mostavassoli/what-happens-when-a-40-second-llm-call-outlives-kafkas-30-second-lock-2ain)
- [How I proved a Kafka consumer replayed the same offset after a PostgreSQL commit](https://dev.to/mostavassoli/how-i-proved-a-kafka-consumer-replayed-the-same-offset-after-a-postgresql-commit-5cgo)
- [Two Kafka workers made different decisions. My test saw one row.](https://dev.to/mostavassoli/two-kafka-workers-made-different-decisions-my-test-saw-one-row-el)
