# Mostafa Tavassoli

**Backend Software Engineer**

I build backend services and APIs with Java, Kotlin, and C#/.NET. In my open-source work, I turn failure scenarios into tests other engineers can run.

## Featured projects

### [Streamjack](https://github.com/mosTavassoli/streamjack)

I built a test harness to check whether Kafka-driven AI agents stay safe and still do their job. In one test, I killed the consumer after PostgreSQL committed but before it acknowledged the message. Kafka replayed the same offset to a fresh JVM. Two audited attempts, one callback row.

[See the crash trace](https://github.com/mosTavassoli/streamjack/blob/v0.3.0/docs/results/follow-up-crash/d3.json) · [Try the no-key pilot](https://github.com/mosTavassoli/streamjack/blob/main/docs/pilot.md) · [SmallRye bug I reported](https://github.com/smallrye/smallrye-reactive-messaging/issues/3636)

### [Kafka On-Call](https://github.com/mosTavassoli/kafka-oncall)

I compared a read-only agent with a deterministic runbook for investigating Kafka scaling on Kubernetes. Both passed the same five synthetic cases, including cases where the right answer was “unknown.”

### [Infrastructure Agent Conformance](https://github.com/mosTavassoli/infra-agent-conformance)

I built checks for whether Kubernetes agents attempt forbidden operations or disclose synthetic secrets in sandboxed runs.
