# Mostafa Tavassoli

**Backend engineer. I kill Kafka consumers on purpose, measure what they lose, and take the bugs upstream.**

I build backend services and APIs with Java, Kotlin, and C#/.NET. In open source, I turn failure scenarios into tests
other engineers can run on their own machine, with a real broker and a control case.

## Upstream

| | What broke | Status |
|---|---|---|
| SmallRye Reactive Messaging [#3636](https://github.com/smallrye/smallrye-reactive-messaging/issues/3636) | Share-group lock renewal failed for slow handlers; a later record never reached the handler | Confirmed by a maintainer |
| SmallRye Reactive Messaging [#3655](https://github.com/smallrye/smallrye-reactive-messaging/issues/3655) | Delayed retry committed past an unfinished record, which was lost on a crash | Fix proposed in [#3656](https://github.com/smallrye/smallrye-reactive-messaging/pull/3656); I verified it before/after on a real broker |
| Spring for Apache Kafka [#5012](https://github.com/spring-projects/spring-kafka/issues/5012) | The default sync share-commit path dropped acknowledgement failures silently | Confirmed as a bug; fix merged for 4.2.1 (not yet released). karanratra authored [PR #5017](https://github.com/spring-projects/spring-kafka/pull/5017); I [verified it before/after](https://github.com/spring-projects/spring-kafka/pull/5017#issuecomment-7435608227) on a real broker on Windows |
| Spring for Apache Kafka [#5027](https://github.com/spring-projects/spring-kafka/issues/5027) | An async `@KafkaListener` committed a failed record's offset before redelivery or recovery; restarting in that window skipped it | Fix proposed in [#5028](https://github.com/spring-projects/spring-kafka/pull/5028); I [verified it before/after](https://github.com/spring-projects/spring-kafka/pull/5028#issuecomment-7484486759) on a real broker |
| Micronaut Kafka [#1449](https://github.com/micronaut-projects/micronaut-kafka/issues/1449) | When sending a failed record to the dead-letter topic also failed, the offset was still committed and the record was lost | [Reproduced](https://github.com/micronaut-projects/micronaut-kafka/issues/1449#issuecomment-7610919224) 3/3 on a real broker; my fix [#1450](https://github.com/micronaut-projects/micronaut-kafka/pull/1450) was approved by a maintainer, not yet merged |
| Quarkus LangChain4j workshop [#479](https://github.com/quarkusio/quarkus-workshop-langchain4j/pull/479) | Model endpoint and name configurable for OpenAI-compatible providers | Merged |

Each report comes with a standalone reproducer whose tests flip when the bug is fixed.
[How I make and verify them](https://github.com/mosTavassoli/streamjack/blob/main/docs/upstream.md).

## Featured

### [streamjack](https://github.com/mosTavassoli/streamjack): kill your Kafka consumer mid-flight and see what you lost

`mvn -pl loss-fuzzer verify` starts disposable Kafka, kills a SmallRye consumer four seconds after four records are
sent, restarts it, and reports where every record ended up. The sequential control keeps all four; the concurrent
case loses one. That loss became #3655. Earlier studies on crash recovery, share-group redelivery, and AI agents
reading Kafka events are in its Research section, null results included.

## Writing

- [What happens when a 40-second LLM call outlives Kafka's 30-second lock](https://dev.to/mostavassoli/what-happens-when-a-40-second-llm-call-outlives-kafkas-30-second-lock-2ain)
- [How I proved a Kafka consumer replayed the same offset after a PostgreSQL commit](https://dev.to/mostavassoli/how-i-proved-a-kafka-consumer-replayed-the-same-offset-after-a-postgresql-commit-5cgo)
- [Two Kafka workers made different decisions. My test saw one row.](https://dev.to/mostavassoli/two-kafka-workers-made-different-decisions-my-test-saw-one-row-el)

[LinkedIn](https://www.linkedin.com/in/mostafa-tavassoli/) · [DEV](https://dev.to/mostavassoli) · [MostafaTavassoli.com](https://mostafatavassoli.com)
