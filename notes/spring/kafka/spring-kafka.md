---
title: Spring for Apache Kafka
tags: [kafka, spring-kafka, spring-boot, messaging, reliability]
learned: 2026-12-17
aliases: [spring-kafka-consumer]
order: 1
---
## TL;DR
Spring for Apache Kafka (`spring-kafka`) wraps the Kafka clients in Spring idioms: `KafkaTemplate` sends and returns a `CompletableFuture`, and `@KafkaListener` methods run on listener containers that own the consumer, poll it and commit offsets. Boot configures almost everything from `spring.kafka.*`. Delivery is **at-least-once** by default, so handlers must be [[idempotency|idempotent]]; errors are handled once in the container's `DefaultErrorHandler` (retry with back-off, then a dead-letter topic), and Kafka transactions give exactly-once only for read → process → write inside Kafka. Current line: 4.2.x (Nov 2026; Kafka clients 4.4, Spring Framework 7.1, Boot 4.2), KRaft-only, no Spring Retry, Jackson 3 by default.

## Key points

![How a record moves: KafkaTemplate and ProducerFactory on the sending side, listener container and ConsumerFactory on the receiving side](assets/spring-kafka-send-receive-flow.png)

### Overview and setup
Spring for Apache Kafka (`spring-kafka`) wraps the Kafka clients in Spring idioms: `KafkaTemplate` for sending (*Producer: KafkaTemplate*) and `@KafkaListener` methods driven by listener containers for receiving (*Consumer: @KafkaListener and containers*). Spring Boot auto-configures the factories, the template and `KafkaAdmin` from `spring.kafka.*`. The current line is 4.2.x (GA Nov 2026, Kafka clients 4.4, Spring Framework 7.1, Boot 4.2); 4.x is KRaft-only and dropped Spring Retry.

#### Versions
| spring-kafka | kafka-clients | Spring Framework | Spring Boot | Min Java |
|---|---|---|---|---|
| 4.2.x | 4.4.x | 7.1.x | 4.2.x | 17 |
| 4.1.x | 4.2.x | 7.0.x | 4.1.x | 17 |
| 4.0.x | 4.1.x | 7.0.x | 4.0.x | 17 |
| 3.3.x | 3.9.x | 6.2.x | 3.5.x | 17 |

- Let Boot pick the versions. To run newer clients than Boot manages, override the `kafka.version` property.

#### What changed in 4.x
- **KRaft only:** all ZooKeeper code is gone, `EmbeddedKafkaBroker` included ([[raft-explained]]).
- **New rebalance protocol (KIP-848)** via `group.protocol=consumer`: the broker assigns partitions.
- **Share consumers / Kafka Queues (KIP-932)** via `ShareKafkaListenerContainerFactory` (early access in 4.0, improved in 4.1).
- **Spring Retry removed:** retry and back-off use Spring Framework 7's core retry support; `@RetryableTopic` now takes Spring Kafka's own `@BackOff` (*Error handling and retry topics*).
- **Jackson 3** is preferred when present; the Jackson 2 JSON classes are deprecated for removal (*Serialization and message conversion*).
- **Kafka Streams DLQ (KIP-1034)** exception handlers in 4.1 (*Kafka Streams*).

#### Dependencies
- Boot 4: `spring-boot-starter-kafka` and `spring-boot-starter-kafka-test` (test scope). Boot 3.x used plain `org.springframework.kafka:spring-kafka`.
- Without Boot: `spring-kafka` and `spring-kafka-test`, then declare `ConsumerFactory`, `ConcurrentKafkaListenerContainerFactory`, `ProducerFactory` and `KafkaTemplate` beans yourself and add `@EnableKafka`.
- The default container factory bean name is `kafkaListenerContainerFactory`; a listener uses it unless `containerFactory` names another.

#### Topics as beans
- A `KafkaAdmin` bean creates every `NewTopic` bean at startup and adds partitions if an existing topic has fewer. Boot registers `KafkaAdmin` for you.
- `TopicBuilder.name(..).partitions(n).replicas(r).config(k, v)`; `.compact()` for compacted topics; `KafkaAdmin.NewTopics` declares several at once.
- Partitions can be increased but never decreased; adding partitions changes key → partition mapping ([[kafka-architecture]]).

| `KafkaAdmin` option | Default | Effect |
|---|---|---|
| `fatalIfBrokerNotAvailable` | `false` | fail startup if the broker is unreachable |
| `autoCreate` | `true` | create/alter topics at startup; `false` = call `initialize()` yourself |
| `modifyTopicConfigs` | `false` | update configs of existing topics to match the beans |
| `operationTimeout` / `closeTimeout` | 30 s / 10 s | admin call and close timeouts |

- At runtime: `createOrModifyTopics(...)`, `describeTopics(...)`, `clusterId()`.

#### Example
```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    consumer:
      group-id: provisioning
      auto-offset-reset: earliest
```
```java
@SpringBootApplication
public class ProvisioningApplication {

    public static void main(String[] args) {
        SpringApplication.run(ProvisioningApplication.class, args);
    }

    @Bean
    public NewTopic activations() {
        return TopicBuilder.name("esim.activation")
                .partitions(6)
                .replicas(3)
                .config(TopicConfig.RETENTION_MS_CONFIG, "604800000")
                .build();
    }

    @KafkaListener(id = "activation-listener", topics = "esim.activation")
    public void onActivation(String payload) {
        log.info("received {}", payload);
    }

    @Bean
    public ApplicationRunner smokeTest(KafkaTemplate<String, String> template) {
        return args -> template.send("esim.activation", "iccid-8999", "{\"msisdn\":\"996555000111\"}");
    }
}
```

### Producer: KafkaTemplate
`KafkaTemplate` wraps a producer from a `ProducerFactory` and returns a `CompletableFuture<SendResult<K, V>>` from every `send`. It is thread-safe, so one template per producer configuration is enough. Handle the future (log, retry or fail), because `send` itself returns before the broker acknowledged anything. `RoutingKafkaTemplate` picks a producer per topic, `ReplyingKafkaTemplate` does request/reply over Kafka.

#### KafkaTemplate API
- `send(topic, value)`, `send(topic, key, value)`, `send(topic, partition, key, value)`, `send(topic, partition, timestamp, key, value)`, `send(ProducerRecord)`, `send(Message<?>)`.
- `sendDefault(...)` needs `setDefaultTopic(...)` (Boot: `spring.kafka.template.default-topic`).
- With `send(Message<?>)` the routing comes from headers: `KafkaHeaders.TOPIC`, `KEY`, `PARTITION`, `TIMESTAMP`.
- `partitionsFor(topic)`, `flush()`, `execute(ProducerCallback)` for raw producer access, `executeInTransaction(...)` for local transactions (*Transactions and exactly-once*).

#### Handling the result
- Non-blocking: `whenComplete((result, ex) -> ...)`; `result.getRecordMetadata()` gives topic, partition, offset.
- Blocking: `send(...).get(10, SECONDS)` when the caller must know the outcome (e.g. before answering an HTTP request). Always pass a timeout.
- Failures are `KafkaProducerException`; `getFailedProducerRecord()` returns the record.
- A cross-cutting hook: `template.setProducerListener(...)` with `onSuccess` / `onError`. The default `LoggingProducerListener` logs errors only.
- Producer-side retries, `acks`, idempotence and batching are plain client settings ([[kafka-producer]]); the template does not retry on its own.

#### ProducerFactory
- `DefaultKafkaProducerFactory` shares **one** thread-safe producer across all callers by default.
- `setProducerPerThread(true)`: a producer per thread; call `closeThreadBoundProducer()` when the thread is done.
- `setTransactionIdPrefix(...)` enables transactions; producers are then cached per transaction.
- `updateConfigs(...)` / `removeConfig(...)` change settings for producers created afterwards; `addListener(...)` hooks producer creation and closing (Micrometer client metrics use it).

#### RoutingKafkaTemplate
- Maps topic-name `Pattern`s to producer factories, first match wins; useful when some topics need a different serializer.
- No transactions, `execute`, `flush` or `metrics`.

#### Request/reply
- `ReplyingKafkaTemplate` adds `REPLY_TOPIC` and `CORRELATION_ID` headers to the request and completes a `RequestReplyFuture` when a matching reply arrives on a reply container you supply.
- The server side is a normal listener with `@SendTo` (no value = reply to the topic from the `REPLY_TOPIC` header).
- Give each instance its own reply group (or its own reply partitions); otherwise another instance consumes your reply and the future times out.
- `AggregatingReplyingKafkaTemplate` collects replies from several consumers (scatter-gather) until a release strategy says done.
- Request/reply over a log adds latency and coupling; prefer HTTP/gRPC for truly synchronous calls ([[message-queues-and-streams]]).

#### Example
```java
@Service
@RequiredArgsConstructor
@Slf4j
public class ActivationPublisher {
    private final KafkaTemplate<String, ActivationRequested> template;

    public void publish(ActivationRequested evt) {
        template.send("esim.activation", evt.iccid(), evt)   // key = ICCID keeps one SIM's events ordered
                .whenComplete((result, ex) -> {
                    if (ex == null) {
                        RecordMetadata md = result.getRecordMetadata();
                        log.info("activation {} -> {}-{}@{}", evt.iccid(), md.topic(), md.partition(), md.offset());
                    } else {
                        log.error("activation {} not published", evt.iccid(), ex);
                    }
                });
    }

    public void publishOrFail(ActivationRequested evt) throws Exception {
        template.send("esim.activation", evt.iccid(), evt).get(10, TimeUnit.SECONDS);
    }
}

// request/reply wiring
@Bean
public ReplyingKafkaTemplate<String, String, String> replyingTemplate(
        ProducerFactory<String, String> pf,
        ConcurrentKafkaListenerContainerFactory<String, String> factory) {
    var replies = factory.createContainer("profile.replies");
    replies.getContainerProperties().setGroupId("profile-replies-" + UUID.randomUUID());
    replies.setAutoStartup(false);
    return new ReplyingKafkaTemplate<>(pf, replies);
}
```

### Consumer: @KafkaListener and containers
`@KafkaListener` runs on a listener container that owns the `KafkaConsumer`, polls it on its own thread, calls your method and commits offsets. N consumer threads (`concurrency`) each own some partitions of the group. Offsets are committed after the record (or batch) is processed, so a crash mid-processing means **at-least-once** delivery and the handler must be [[idempotency|idempotent]]. Errors are handled once in the container's error handler (*Error handling and retry topics*), not in try/catch inside the listener.

#### Containers, concurrency, partitions
| Container | Use |
|---|---|
| `KafkaMessageListenerContainer` | one consumer, one thread, all assigned partitions |
| `ConcurrentMessageListenerContainer` | `concurrency` child containers, partitions spread across them |
| `ShareKafkaMessageListenerContainer` | share-group consumer (Kafka Queues, KIP-932), no partition ownership |

- A partition is owned by exactly one consumer in the group, so `concurrency` > partitions leaves threads idle ([[kafka-architecture]]).
- Ordering holds only within a partition: key messages by aggregate id (*Producer: KafkaTemplate*).
- Same `groupId` → work is split; different `groupId` → each group gets every record.

```anim
kafka-consumer-group
```

#### @KafkaListener attributes
| Attribute | Purpose |
|---|---|
| `id` | container id; also the `group.id` unless `idIsGroup = false` or `groupId` is set |
| `topics` / `topicPattern` / `topicPartitions` | names, regex, or explicit partitions with initial offsets (`@TopicPartition`, `@PartitionOffset`) |
| `groupId`, `concurrency`, `containerFactory` | override the factory's values |
| `autoStartup`, `batch` | start later via the registry; batch mode on/off |
| `filter`, `errorHandler` | bean names of a `RecordFilterStrategy` / `KafkaListenerErrorHandler` |
| `properties`, `clientIdPrefix`, `info` | consumer overrides (`"max.poll.records:100"`), `client.id` prefix, value in `KafkaHeaders.LISTENER_INFO` |

- All attributes take `${...}` placeholders and `#{...}` SpEL; `__listener` is the bean hosting the method.
- Class-level `@KafkaListener` + `@KafkaHandler` methods dispatch by payload type; `@KafkaHandler(isDefault = true)` catches the rest.
- Method parameters: the converted payload, `ConsumerRecord`, `Message<?>`, `@Payload`, `@Header(KafkaHeaders.RECEIVED_KEY / RECEIVED_PARTITION / OFFSET / RECEIVED_TIMESTAMP / GROUP_ID)`, `@Headers Map`, `Acknowledgment`, `Consumer`. Batch: `List<T>`, `List<ConsumerRecord>`, `ConsumerRecords`. `@Valid` on the payload + a validator registered via `KafkaListenerConfigurer`.
- Hand-wired containers take a listener interface: `MessageListener`, `AcknowledgingMessageListener`, `ConsumerAware...`, and `BatchMessageListener` variants. Never call `poll()`, `commit*` or `wakeup()` on the passed `Consumer`.

#### Acknowledgement modes
| `AckMode` | Commit when |
|---|---|
| `BATCH` (default) | all records from one `poll()` are processed |
| `RECORD` | after each record |
| `TIME` / `COUNT` / `COUNT_TIME` | batch processed and `ackTime` / `ackCount` reached |
| `MANUAL` | `ack.acknowledge()` called; queued, committed at the end of the poll batch |
| `MANUAL_IMMEDIATE` | `ack.acknowledge()` called, committed right away |
- `enable.auto.commit` is set to `false` by Spring; the container owns commits.
- `MANUAL_IMMEDIATE` after a DB write still re-delivers on "DB committed, offset commit failed": dedup lives in the DB ([[idempotency]]).
- `ack.nack(Duration)` (batch: `nack(index, sleep)`) seeks back and redelivers after the sleep. `asyncAcks = true` allows out-of-order acks with `MANUAL`; only contiguous offsets are committed.
- `RecordFilterStrategy` returning `true` drops a record before the listener; `setAckDiscarded(true)` still commits it.

#### Rebalance, poll loop, seeking
- `max.poll.interval.ms` (5 min) limits time between polls, `max.poll.records` (500) is the batch size. Slow batches cause eviction, rebalance and re-processing of the same batch: a **rebalance storm**. Lower `max.poll.records` or speed up processing.
- Classic protocol: client-side `partition.assignment.strategy` (`CooperativeStickyAssignor` avoids stop-the-world revocation), `group.instance.id` for static membership. KIP-848: `group.protocol=consumer`, the broker assigns and the strategy setting is ignored.
- `ConsumerAwareRebalanceListener` (`onPartitionsRevokedBeforeCommit` / `AfterCommit`, `onPartitionsAssigned`, `onPartitionsLost`) via `containerProperties.setConsumerRebalanceListener(...)`.
- Extend `AbstractConsumerSeekAware` to seek on assignment or later from any thread: `seekToBeginning`, `seekToEnd`, `seekToTimestamp`, `seekRelative`, `seek(topic, partition, Function)`. Good for replay tools.

#### Lifecycle and share consumers
- Annotated containers are not beans: use `KafkaListenerEndpointRegistry.getListenerContainer(id)` to `pause()`, `resume()`, `stop()`; `pausePartition(tp)` for one partition. Pause takes effect before the next poll and keeps the consumer in the group.
- Events: `ListenerContainerIdleEvent` (set `idleEventInterval`), `NonResponsiveConsumerEvent`, `ConsumerStartedEvent`, `ConsumerStoppedEvent`.
- Share groups: many consumers read the same partitions, each record acknowledged as `ACCEPT`, `RELEASE` (redeliver) or `REJECT` through a `ShareAcknowledgment`. Needs `ShareKafkaListenerContainerFactory` + `DefaultShareConsumerFactory` and share groups enabled on the broker. No ordering guarantee.

#### Example
```java
@Configuration
public class KafkaConsumerConfig {

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, ActivationRequested> kafkaListenerContainerFactory(
            ConsumerFactory<String, ActivationRequested> cf, DefaultErrorHandler errorHandler) {
        var f = new ConcurrentKafkaListenerContainerFactory<String, ActivationRequested>();
        f.setConsumerFactory(cf);
        f.setCommonErrorHandler(errorHandler);            // see "Error handling" below
        f.getContainerProperties().setAckMode(ContainerProperties.AckMode.MANUAL_IMMEDIATE);
        return f;
    }
}

@Component
@RequiredArgsConstructor
public class ActivationListener {
    private final ProvisioningService provisioning;

    @KafkaListener(id = "activation-listener", topics = "esim.activation",
                   groupId = "provisioning", concurrency = "3")
    public void onActivation(ActivationRequested evt,
                             @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
                             @Header(KafkaHeaders.OFFSET) long offset,
                             Acknowledgment ack) {
        provisioning.activate(evt);   // @Transactional: processed_events insert + business write
        ack.acknowledge();
    }
}
```
```yaml
spring:
  kafka:
    consumer:
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JacksonJsonDeserializer
        spring.json.trusted.packages: kg.beeline.esim.events
        max.poll.records: 100
```

### Serialization and message conversion
Kafka `Serializer`/`Deserializer` classes turn bytes into objects in the client; Spring message converters turn an already-deserialized value (usually a `String` or `byte[]`) into the type your listener method declares. In 4.x the Jackson 3 classes (`JacksonJsonSerializer`, `JacksonJsonDeserializer`, …) are the default and the Jackson 2 ones are deprecated for removal. Always wrap the real deserializer in `ErrorHandlingDeserializer`, or one bad record blocks the partition forever.

#### Jackson 3 vs Jackson 2 classes
| Jackson 3 (4.x, preferred) | Jackson 2 (deprecated) |
|---|---|
| `JacksonJsonSerializer` / `JacksonJsonDeserializer` | `JsonSerializer` / `JsonDeserializer` |
| `JacksonJsonSerde` | `JsonSerde` |
| `DefaultJacksonJavaTypeMapper` | `DefaultJackson2JavaTypeMapper` |
| `JsonKafkaHeaderMapper` | `DefaultKafkaHeaderMapper` |
| `JacksonJsonMessageConverter` / `StringJacksonJsonMessageConverter` | `JsonMessageConverter` / `StringJsonMessageConverter` |

- The Jackson 3 classes take a `tools.jackson.databind.json.JsonMapper` instead of an `ObjectMapper`.

#### JSON properties
| Property | Side | Meaning |
|---|---|---|
| `spring.json.add.type.headers` | serializer | add `__TypeId__` headers (default `true`) |
| `spring.json.type.mapping` | both | token ↔ class map (`activation:kg.beeline.esim.events.ActivationRequested`), so producer and consumer can use different classes |
| `spring.json.trusted.packages` | deserializer | packages allowed for type-header deserialization; `*` trusts all |
| `spring.json.use.type.headers` | deserializer | honour type headers (default `true`) |
| `spring.json.value.default.type` / `key.default.type` | deserializer | fallback type when there is no header |
| `spring.json.remove.type.headers` | deserializer | strip type headers after use (default `true`) |

- Properties configure deserializers that Kafka instantiates by class name. If you pass serializer **instances** to the factory constructor, configure them in code; factory properties are then ignored for those instances.
- Type headers carry Java class names: across services prefer `type.mapping` tokens or `use.type.headers=false` + a default type, so a package rename does not break consumers ([[message-schema-evolution]]).

#### ErrorHandlingDeserializer
- Deserialization happens inside `poll()`, before the listener. A failing record makes the consumer throw on every poll and never move past it.
- `ErrorHandlingDeserializer` wraps the delegate (`spring.deserializer.key.delegate.class` / `value.delegate.class`), catches the failure and hands the container a record with a `null` value and the exception in a header.
- The error handler treats `DeserializationException` as not retryable and sends the raw bytes to the recoverer / DLT (*Error handling and retry topics*).

#### Other serializers
- `DelegatingByTopicSerializer` / `DelegatingByTopicDeserializer`: serde per topic pattern.
- `DelegatingByTypeSerializer`: serializer per payload class (handy for a DLT template that sends both POJOs and `byte[]`).
- `ToStringSerializer` / `ParseStringDeserializer`: text form of any object.
- `RetryingDeserializer`: retries a delegate that fails transiently (schema registry lookups).

#### Message conversion in listeners
- With a `StringDeserializer` or `ByteArrayDeserializer` on the consumer, set `factory.setRecordMessageConverter(new StringJacksonJsonMessageConverter())`; the target type comes from the method signature. One consumer factory then serves listeners of different payload types.
- Batch listeners: `new BatchMessagingMessageConverter(new StringJacksonJsonMessageConverter())`.
- `JacksonProjectingMessageConverter` binds payloads to Spring Data projection interfaces (read a few fields without a full class).

#### Headers
- `KafkaHeaderMapper` maps Spring `MessageHeaders` ↔ Kafka record headers. `JsonKafkaHeaderMapper` (default with Jackson) writes non-`String` values as JSON, records their types in `spring_json_header_types`, and on inbound rebuilds only trusted types. `SimpleKafkaHeaderMapper` maps raw `byte[]` only.

#### Example
```yaml
spring:
  kafka:
    producer:
      value-serializer: org.springframework.kafka.support.serializer.JacksonJsonSerializer
      properties:
        spring.json.type.mapping: activation:kg.beeline.esim.events.ActivationRequested
    consumer:
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JacksonJsonDeserializer
        spring.json.trusted.packages: kg.beeline.esim.events
        spring.json.type.mapping: activation:kg.beeline.esim.events.ActivationRequested
```
```java
@Bean
public ConsumerFactory<String, ActivationRequested> activationConsumerFactory(KafkaProperties props) {
    var delegate = new JacksonJsonDeserializer<>(ActivationRequested.class)
            .trustedPackages("kg.beeline.esim.events");
    return new DefaultKafkaConsumerFactory<>(props.buildConsumerProperties(),
            new StringDeserializer(), new ErrorHandlingDeserializer<>(delegate));
}
```

### Error handling and retry topics
The container's `DefaultErrorHandler` retries a failed record in place with a `BackOff`, then hands it to a `ConsumerRecordRecoverer` (log by default, or `DeadLetterPublishingRecoverer` for a DLT). In-place retries block the partition, so long or slow retries belong in non-blocking retry topics (`@RetryableTopic`). Errors that will never succeed (deserialization, validation) skip retries and go straight to the recoverer. The concepts behind DLQs are in [[dead-letter-queues-and-retries]]; this part is the Spring Kafka API.

#### Where errors are handled
- **Listener level:** `KafkaListenerErrorHandler` (`@KafkaListener(errorHandler = "bean")`) can return a fallback value or rethrow; mostly for `@SendTo` replies.
- **Container level:** `CommonErrorHandler` via `factory.setCommonErrorHandler(...)`; one handler for record and batch listeners. Boot wires a single `CommonErrorHandler` bean automatically.

#### DefaultErrorHandler
- On failure it seeks the failed record and the rest of the poll back; they come again on the next poll. The partition waits while it retries.
- After the back-off is exhausted the recoverer runs and the offset of the recovered record is committed (`ackAfterHandle`, default `true`).
- Back-offs come from `org.springframework.util.backoff`: `FixedBackOff(interval, maxAttempts)`, `ExponentialBackOff` (capped by `maxElapsedTime`), `ExponentialBackOffWithMaxRetries` (capped by attempts).
- `setBackOffFunction((record, ex) -> ...)` picks a back-off per record or exception; `setSeekAfterError(false)` retries inside the same poll.
- Not retried by default: `DeserializationException`, `MessageConversionException`, `ConversionException`, `MethodArgumentResolutionException`, `NoSuchMethodException`, `ClassCastException`. Adjust with `addNotRetryableExceptions(...)`, `addRetryableExceptions(...)`, or `defaultFalse()` to retry only what you list.
- Keep `max.poll.interval.ms` above the total back-off, or the retrying consumer is kicked out of the group (*Consumer: @KafkaListener and containers*).

#### Batch listeners
- Throw `BatchListenerFailedException("msg", ex, index)` (or pass the failing record): records before the index are committed, retries start at the failed one, only it goes to the recoverer.
- Any other exception retries the whole batch, then recovers each record.

#### DeadLetterPublishingRecoverer
- Default target: `<topic>-dlt`, **same partition**, so the DLT needs at least as many partitions; otherwise give a resolver returning `new TopicPartition(rec.topic() + ".DLT", -1)` (`-1` lets Kafka choose).
- Adds headers `kafka_dlt-exception-fqcn`, `-exception-message`, `-exception-stacktrace`, `-original-topic`, `-original-partition`, `-original-offset`, `-original-timestamp`, `-original-consumer-group`.
- For `ErrorHandlingDeserializer` failures it publishes the original raw bytes: the template needs a `ByteArraySerializer` or a `DelegatingByTypeSerializer` (*Serialization and message conversion*). A `Map<Class<?>, KafkaOperations>` picks a template per value type.

#### Non-blocking retries: @RetryableTopic
- A failed record is forwarded to a retry topic and consumed again after a delay; the main topic keeps flowing. Order within a key is lost, so the handler must tolerate it ([[idempotency]]).
- 4.x: the attribute is `backOff` and takes Spring Kafka's own `@BackOff` (replaced Spring Retry's `@Backoff`). String attributes accept durations (`"500ms"`, `"2s"`), placeholders and SpEL.
- Default topics: `payments-retry-0`, `payments-retry-1`, … and `payments-dlt`; a fixed back-off reuses a single `-retry` topic. `@DltHandler` method in the same class handles the DLT.
- Enable with `@EnableKafkaRetryTopic`, or extend `RetryTopicConfigurationSupport` for global tweaks; Boot: `spring.kafka.retry.topic.*`. Programmatic form: `RetryTopicConfigurationBuilder`.

| Option | Values |
|---|---|
| `dltStrategy` | `ALWAYS_RETRY_ON_ERROR` (default), `FAIL_ON_ERROR`, `NO_DLT` |
| `sameIntervalTopicReuseStrategy` | `SINGLE_TOPIC` (default), `MULTIPLE_TOPICS` |
| `topicSuffixingStrategy` | `SUFFIX_WITH_INDEX_VALUE` (default), `SUFFIX_WITH_DELAY_VALUE` |
| `include` / `exclude` | exceptions that do / do not trigger retry |
| `numPartitions`, `replicationFactor` | for auto-created retry topics |

#### Stopping instead of skipping
- `CommonContainerStoppingErrorHandler` stops the container after an unrecoverable error (when skipping a record is worse than stopping). `CommonDelegatingErrorHandler` routes exception types to different handlers.

#### Example
```java
@Bean
public DefaultErrorHandler errorHandler(KafkaTemplate<Object, Object> template) {
    var recoverer = new DeadLetterPublishingRecoverer(template,
            (rec, ex) -> new TopicPartition(rec.topic() + ".DLT", -1));
    var backOff = new ExponentialBackOff(1_000, 2.0);
    backOff.setMaxElapsedTime(30_000);
    var handler = new DefaultErrorHandler(recoverer, backOff);
    handler.addNotRetryableExceptions(ActivationValidationException.class);
    return handler;
}

@Component
@Slf4j
public class PaymentListener {

    @RetryableTopic(
        attempts = "4",                                    // 1 original + 3 retries
        backOff = @BackOff(delayString = "1s", multiplier = 2.0, maxDelayString = "10s"),
        exclude = { PaymentValidationException.class },
        dltStrategy = DltStrategy.FAIL_ON_ERROR)
    @KafkaListener(id = "payments", topics = "payments")
    public void pay(PaymentRequested p) {
        billing.charge(p);
    }

    @DltHandler
    public void dlt(PaymentRequested p, @Header(KafkaHeaders.RECEIVED_TOPIC) String topic) {
        log.warn("gave up on payment {} from {}", p.id(), topic);
    }
}
```

### Transactions and exactly-once
A `transactionIdPrefix` on the producer factory makes every `KafkaTemplate` send run in a Kafka transaction and lets the listener container add the consumed offsets to that transaction. That gives exactly-once for **read → process → write inside Kafka**. A database write is not part of it: Kafka + DB is best-effort ordering, so consumers stay idempotent and the [[outbox-pattern]] is still the tool for "DB change and event together". Background: [[exactly-once-myth]], [[delivery-guarantees]].

#### Enabling
- Boot: `spring.kafka.producer.transaction-id-prefix: tx-`. Boot then creates a `KafkaTransactionManager` and wires it into the default container factory.
- Without Boot: `pf.setTransactionIdPrefix("tx-")` and `factory.getContainerProperties().setKafkaAwareTransactionManager(new KafkaTransactionManager<>(pf))`.
- Downstream consumers must use `isolation.level=read_committed`, otherwise they also see records from aborted transactions.

#### Three ways to run a transaction
| Style | How | Notes |
|---|---|---|
| Container-managed | the container starts a transaction around the listener | consumed offsets go into the transaction; an exception rolls back sends and offsets |
| Declarative | `@Transactional("kafkaTransactionManager")` on a method that calls `template.send` | for producer-only code paths |
| Local | `template.executeInTransaction(ops -> { ops.send(...); return true; })` | commits on return, aborts on exception, ignores any outer transaction |

#### What happens on rollback
- The sends are aborted (invisible to `read_committed` readers) and the offset is not committed.
- The `AfterRollbackProcessor` (default `DefaultAfterRollbackProcessor`) re-seeks the partitions and, like `DefaultErrorHandler`, can recover the record (e.g. publish to a DLT) after N attempts. With transactions on, it replaces the error handler's retry role (*Error handling and retry topics*).

#### Rules and caveats
- `transactional.id` = prefix + suffix; producers are pooled. For producer-only transactions each application instance needs a **unique prefix**, or instances fence each other's producers.
- A non-transactional send on a transactional template throws unless `setAllowNonTransactional(true)`.
- Only EOS mode V2 is supported: one producer per container thread handles all its partitions safely (fencing by consumer group metadata).
- Kafka + database: put `@Transactional` (the JDBC/JPA manager) on the service called from the listener. It commits first, then the container commits the Kafka transaction. If the Kafka commit fails after the DB commit, the record is redelivered: not XA, make the DB write idempotent ([[idempotency]], [[spring-transactional]]).
- `ChainedKafkaTransactionManager` is deprecated; do not build new code on it.
- Transactions cost latency (extra round trips to the transaction coordinator) and markers in the log; use them where duplicates downstream are really a problem.

#### Example
```yaml
spring:
  kafka:
    producer:
      transaction-id-prefix: enricher-tx-
    consumer:
      isolation-level: read_committed
```
```java
@Component
@RequiredArgsConstructor
public class UsageEnricher {
    private final KafkaTemplate<String, EnrichedUsage> template;
    private final TariffLookup tariffs;

    // consumed offset and the produced record commit or abort together
    @KafkaListener(id = "usage-enricher", topics = "usage.raw")
    public void enrich(UsageRecord in) {
        var tariff = tariffs.forMsisdn(in.msisdn());
        template.send("usage.enriched", in.msisdn(), EnrichedUsage.of(in, tariff));
    }
}

@Service
@RequiredArgsConstructor
public class ReportPublisher {
    private final KafkaTemplate<String, DailyReport> template;

    public void publishAll(List<DailyReport> reports) {
        template.executeInTransaction(ops -> {
            reports.forEach(r -> ops.send("reports.daily", r.regionId(), r));
            return true;   // all reports visible together, or none
        });
    }
}
```

### Kafka Streams
Kafka Streams is a library (not a cluster) that builds a processing topology of `KStream`/`KTable` operations, keeps state in local RocksDB stores backed by changelog topics, and scales by partitions like a consumer group. `@EnableKafkaStreams` registers a `StreamsBuilderFactoryBean`: you declare the topology as `KStream` beans, Spring builds it and starts/stops the `KafkaStreams` instance with the application context. Add `org.apache.kafka:kafka-streams` to the classpath.

#### Concepts in one paragraph each
- **KStream** is an event stream (every record is a fact); **KTable** is a changelog view (latest value per key); **GlobalKTable** is fully replicated to every instance for joins without co-partitioning.
- `application.id` is the consumer group id and the prefix of internal topics (repartition, changelog). Changing it starts from scratch.
- Stateful operations (`count`, `aggregate`, joins, windows) write to state stores; `groupBy` on a new key triggers a repartition topic. Parallelism = number of input partitions (tasks).
- `processing.guarantee=exactly_once_v2` makes read → state update → write atomic using Kafka transactions (*Transactions and exactly-once*).

#### Spring configuration
- A `KafkaStreamsConfiguration` bean named `KafkaStreamsDefaultConfiguration.DEFAULT_STREAMS_CONFIG_BEAN_NAME` with `application.id`, `bootstrap.servers`, default serdes. Boot builds it from `spring.kafka.streams.*`; `application-id` defaults to `spring.application.name`.
- Topology beans take a `StreamsBuilder` parameter and return the source `KStream`.

#### StreamsBuilderFactoryBean hooks
- `setStreamsUncaughtExceptionHandler(...)`: replace the thread, shut down the client, or shut down the whole application.
- `setStateListener(...)`, `setKafkaStreamsCustomizer(...)`, `setInfrastructureCustomizer(...)`.
- `getKafkaStreams()` returns the running instance (interactive queries); `KafkaStreamsInteractiveQueryService` wraps state store lookups with retry.
- `setCleanupConfig(new CleanupConfig(true, false))` calls `cleanUp()` (wipes local state) on start and/or stop.
- Inject the factory itself by name `&defaultKafkaStreamsBuilder` (the `&` asks for the FactoryBean, not its product).

#### Serdes and helpers
- `JacksonJsonSerde<T>` for JSON values (Jackson 3; `JsonSerde` is the deprecated Jackson 2 form, *Serialization and message conversion*).
- `HeaderEnricherProcessor` adds headers computed by SpEL; `MessagingProcessor` / `MessagingFunction` let a Spring Integration-style function take part in a topology.

#### Error handling
| Handler | When |
|---|---|
| `RecoveringDeserializationExceptionHandler` | a record cannot be deserialized; publish it to a DLT via a `DeadLetterPublishingRecoverer` |
| `RecoveringProcessingExceptionHandler` (4.1+) | a processor throws while handling a record |
| `RecoveringProductionExceptionHandler` (4.1+) | writing a result record fails |

- In 4.1+ these align with Kafka's native Streams DLQ (KIP-1034, Kafka 4.2+). The recoverer bean is set through Streams properties such as `spring.deserialization.recoverer`.
- Without a handler, the default deserialization behaviour is to fail the stream thread: one poison record stops the app.

#### Example
```java
@Configuration
@EnableKafkaStreams
public class UsageStreamsConfig {

    @Bean(name = KafkaStreamsDefaultConfiguration.DEFAULT_STREAMS_CONFIG_BEAN_NAME)
    public KafkaStreamsConfiguration streamsConfig() {   // Boot builds this from spring.kafka.streams.*
        return new KafkaStreamsConfiguration(Map.of(
                StreamsConfig.APPLICATION_ID_CONFIG, "usage-per-subscriber",
                StreamsConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092",
                StreamsConfig.PROCESSING_GUARANTEE_CONFIG, StreamsConfig.EXACTLY_ONCE_V2,
                StreamsConfig.DEFAULT_KEY_SERDE_CLASS_CONFIG, Serdes.String().getClass(),
                StreamsConfig.DEFAULT_VALUE_SERDE_CLASS_CONFIG, Serdes.Long().getClass()));
    }

    // total MB used per subscriber in 1-hour windows
    @Bean
    public KStream<String, Long> usagePerHour(StreamsBuilder builder) {
        KStream<String, Long> usage = builder.stream("usage.mb");   // key = MSISDN, value = MB
        usage.groupByKey()
             .windowedBy(TimeWindows.ofSizeWithNoGrace(Duration.ofHours(1)))
             .reduce(Long::sum, Materialized.as("usage-hourly"))
             .toStream((windowedKey, mb) -> windowedKey.key() + "@" + windowedKey.window().startTime())
             .to("usage.hourly", Produced.with(Serdes.String(), Serdes.Long()));
        return usage;
    }
}
```

### Testing with spring-kafka-test
`spring-kafka-test` gives an in-process KRaft broker (`EmbeddedKafkaKraftBroker`), the `@EmbeddedKafka` annotation for JUnit 5 and Spring tests, and helpers in `KafkaTestUtils` and `ContainerTestUtils`. The broker address goes into `spring.kafka.bootstrap-servers`, so Boot clients connect with no extra config. This part is the tooling; how to design async tests (Awaitility, time control, embedded vs Testcontainers) is in [[testing-async-and-kafka-flows]].

#### What changed in 4.x
- ZooKeeper brokers and JUnit 4 support are gone.
- 4.2 also pulls in the kafka-clients test fixtures and BouncyCastle that the Kafka 4.4 embedded broker needs.

#### @EmbeddedKafka attributes
| Attribute | Purpose |
|---|---|
| `count` | number of brokers (default 1) |
| `partitions` | partitions per topic (default 2) |
| `topics` | topics to create; placeholders allowed |
| `brokerProperties` / `brokerPropertiesLocation` | broker config as `key=value` strings or a properties file |
| `bootstrapServersProperty` | property that receives the broker list (default `spring.kafka.bootstrap-servers`) |
| `ports` | fixed listener ports instead of random |

#### KafkaTestUtils
| Method | Use |
|---|---|
| `consumerProps(group, autoCommit, broker)` | consumer config for the embedded broker; sets `auto.offset.reset=earliest` |
| `producerProps(broker)` | producer config for the embedded broker |
| `getSingleRecord(consumer, topic)` | polls and asserts exactly one record |
| `getRecords(consumer[, Duration])` | polls all available records |
| `getCurrentOffset(...)`, `getEndOffsets(...)` | offset assertions |
| `getPropertyValue(obj, "a.b.c")` | read nested private fields (container config) |

#### Waiting for assignment
- A listener that has not got its partitions yet misses records produced with `latest`. Before producing, loop over `registry.getListenerContainers()` and call `ContainerTestUtils.waitForAssignment(container, broker.getPartitionsPerTopic())`.
- With `auto-offset-reset=earliest` plus awaiting the side effect, this is often unnecessary ([[testing-async-and-kafka-flows]]).

#### One broker for the whole run
- `spring.kafka.global.embedded.enabled=true` (in `junit-platform.properties` or as a system property) starts one broker for the entire test plan via `GlobalEmbeddedKafkaTestExecutionListener`. Do not mix it with per-class `@EmbeddedKafka` in the same run.
- With a shared broker, use unique topics or group ids per test class so state does not leak.

#### Without a broker
- `MockConsumerFactory` / `MockProducerFactory` wrap Kafka's `MockConsumer` / `MockProducer` for unit tests.
- Against the real broker image: [[testcontainers]] `KafkaContainer` + Boot's `@ServiceConnection`; slower to start, but it catches broker-version and config differences.

#### Example
```java
@SpringBootTest
@EmbeddedKafka(partitions = 1, topics = { "esim.activation", "esim.activation.DLT" })
class ActivationPublisherTest {

    @Autowired ActivationPublisher publisher;
    @Autowired EmbeddedKafkaBroker broker;

    @Test
    void publishesActivationKeyedByIccid() {
        publisher.publish(new ActivationRequested("8999600000000000001", "996555000111"));

        Map<String, Object> props = KafkaTestUtils.consumerProps("activation-test", "false", broker);
        try (Consumer<String, String> consumer = new DefaultKafkaConsumerFactory<>(props,
                new StringDeserializer(), new StringDeserializer()).createConsumer()) {
            broker.consumeFromAnEmbeddedTopic(consumer, "esim.activation");
            ConsumerRecord<String, String> rec = KafkaTestUtils.getSingleRecord(consumer, "esim.activation");
            assertThat(rec.key()).isEqualTo("8999600000000000001");
            assertThat(rec.value()).contains("996555000111");
        }
    }
}
```

### Boot properties, security and observability
In Spring Boot nearly all Kafka setup is `spring.kafka.*` properties: shared settings at the top, then `producer`, `consumer`, `listener`, `admin`, `template`, `streams` and `retry.topic` groups. Anything Boot has no key for goes under `.properties.*` and is passed to the client unchanged. Security is plain Kafka client config (SASL/SSL), and observability is Micrometer: observations for tracing, timers for send/listener duration, and native client metrics.

#### Property reference (common)
| Property | Purpose |
|---|---|
| `spring.kafka.bootstrap-servers`, `client-id` | broker list and client id prefix for all clients |
| `spring.kafka.properties.*` | any Kafka property for all clients |
| `producer.key-serializer` / `value-serializer` | producer serializers (*Serialization and message conversion*) |
| `producer.acks`, `producer.retries` | `all` / `1` / `0`; producer retries ([[kafka-producer]]) |
| `producer.batch-size` / `buffer-memory` / `compression-type` | throughput tuning |
| `producer.transaction-id-prefix` | enables transactions (*Transactions and exactly-once*) |
| `consumer.group-id`, `auto-offset-reset` | default group; `earliest` / `latest` / `none` |
| `consumer.key-deserializer` / `value-deserializer` | consumer deserializers |
| `consumer.max-poll-records`, `isolation-level` | batch size; `read_committed` / `read_uncommitted` |
| `listener.type`, `ack-mode`, `concurrency` | `single` / `batch`; commit mode; threads per container (*Consumer: @KafkaListener and containers*) |
| `listener.poll-timeout`, `auto-startup`, `immediate-stop` | `poll()` timeout; start with context; stop after the current record instead of the batch |
| `listener.missing-topics-fatal` | fail start if topics are missing (default `false`) |
| `admin.auto-create` / `fail-fast` | `KafkaAdmin` behaviour (*Overview and setup*) |
| `template.default-topic` | topic for `sendDefault` |
| `streams.application-id` / `state-dir` / `replication-factor` | Kafka Streams (*Kafka Streams*) |
| `retry.topic.enabled` / `attempts` / `backoff.*` | Boot-level non-blocking retry (*Error handling and retry topics*) |

- `spring.kafka.(producer|consumer|admin|streams).properties.*` reach only that client type.

#### Security
- `spring.kafka.security.protocol` (`SASL_SSL`, `SSL`), `spring.kafka.ssl.*` for trust/key stores, SASL settings under `properties` (`sasl.mechanism`, `sasl.jaas.config`).
- `spring.kafka.ssl.bundle` points at a Spring Boot SSL bundle instead of individual store settings.
- Secrets come from environment variables or a secret store, never committed YAML ([[secrets-management]]).
- Restrict JSON type headers with `spring.json.trusted.packages`; never `*` for topics with untrusted producers.

#### Observability (Micrometer)
- **Observations / tracing:** `spring.kafka.template.observation-enabled=true` and `spring.kafka.listener.observation-enabled=true` (or `setObservationEnabled(true)` in code). Trace context travels in record headers, so a trace continues from producer to consumer ([[distributed-tracing]]). Customise names and tags with `KafkaTemplateObservationConvention` / `KafkaListenerObservationConvention`.
- **Timers** (when observation is off): `spring.kafka.template` and `spring.kafka.listener` record send and listener durations, tagged by name and result.
- **Client metrics:** Boot binds the native Kafka client metrics through `MicrometerProducerListener` / `MicrometerConsumerListener` on the factories; consumer lag (`records-lag-max`) is the one to alert on.
- **Consumer health:** `ListenerContainerIdleEvent` and `NonResponsiveConsumerEvent` are the usual alert hooks; `KafkaListenerEndpointRegistry` reports which containers run.

#### Example
```yaml
spring:
  kafka:
    bootstrap-servers: kafka-1:9093,kafka-2:9093,kafka-3:9093
    security:
      protocol: SASL_SSL
    ssl:
      trust-store-location: classpath:truststore.p12
      trust-store-password: ${TRUSTSTORE_PASSWORD}
    properties:
      sasl.mechanism: SCRAM-SHA-512
      sasl.jaas.config: >
        org.apache.kafka.common.security.scram.ScramLoginModule required
        username="${KAFKA_USER}" password="${KAFKA_PASSWORD}";
    producer:
      acks: all
      compression-type: zstd
      properties:
        enable.idempotence: true
        linger.ms: 10
    consumer:
      group-id: provisioning
      auto-offset-reset: earliest
      max-poll-records: 100
    listener:
      ack-mode: record
      concurrency: 3
      observation-enabled: true
    template:
      observation-enabled: true
    admin:
      auto-create: false
```

## Pitfalls

### Overview and setup
- Mixing a Boot 3 BOM with spring-kafka 4 (or the reverse) gives `NoSuchMethodError`s at startup; upgrade Boot and spring-kafka together.
- `NewTopic` beans in production need permission to create topics; many clusters forbid it, so set `spring.kafka.admin.auto-create=false` there and create topics through your infra code.
- Increasing partitions on a keyed topic breaks per-key ordering for records already in flight.
- Code that imports `org.springframework.retry` or the old `@Backoff` does not compile on 4.x.

### Producer: KafkaTemplate
- Fire-and-forget `send(...)` with the future ignored: a broker outage drops events silently. Log the failure at least, or use the [[outbox-pattern]] when the event must not be lost.
- Sending inside a DB transaction is not atomic with the commit: the DB can roll back after the event left ([[spring-transactional]]).
- `get()` without a timeout blocks forever when `max.block.ms` and delivery timeouts are large.
- A transactional template throws on a send outside a transaction unless `setAllowNonTransactional(true)`.

### Consumer: @KafkaListener and containers
- A listener annotated with [[spring-transactional|@Transactional]] does **not** make the offset commit transactional with the DB: the DB commits, the commit fails, the record comes again (*Transactions and exactly-once*).
- Catching all exceptions inside the listener hides failures from the error handler: no retries, no DLT, silent data loss.
- `concurrency` above the partition count wastes threads; adding instances beyond it does nothing either.
- Calling `ack.acknowledge()` with the default `BATCH` ack mode throws: manual acks need a `MANUAL*` mode.

### Serialization and message conversion
- `spring.json.trusted.packages` not set: every typed record fails as a deserialization error. Setting it to `*` on topics with untrusted producers lets them choose which class you instantiate.
- No `ErrorHandlingDeserializer`: a single poison record stalls the partition and floods the logs.
- Setting both factory properties and serializer instances, then wondering why the properties have no effect.
- Upgrading to 4.x keeps the deprecated `JsonDeserializer` working, but the class names in YAML must change before the removal release.

### Error handling and retry topics
- Long blocking back-offs stall every record behind the failing one on that partition; use `@RetryableTopic` for "retry in minutes".
- The DLT with fewer partitions than the source topic: the default resolver writes to a partition that does not exist and recovery fails.
- Nobody reads the DLT: alert on its lag and build a replay tool, or the DLT is just a slower way to lose data.
- Retrying a validation error 10 times with back-off wastes time and delays the partition; classify it as not retryable.

### Transactions and exactly-once
- Consumers left on the default `read_uncommitted` read aborted records: the transaction gives them nothing.
- Same `transaction-id-prefix` on every replica for producer-only transactions: `ProducerFencedException` storms.
- Expecting `@Transactional` on a listener to make the DB write and the offset atomic: it does not, the DB just commits first.
- Calling external HTTP services inside the transaction: a rollback re-runs them, so they need idempotency keys too.

### Kafka Streams
- Changing the topology (adding a `groupBy`, renaming a store) between deploys can make the old changelog/repartition topics incompatible; name stores and processors explicitly and plan a reset with `kafka-streams-application-reset`.
- `cleanUp()` on every start throws away local state and forces a full restore from changelogs: slow startup on big stores.
- Using the same `application.id` for two different apps makes them share a group and steal each other's partitions.
- Joins need co-partitioned inputs (same partition count and key); otherwise Streams repartitions or fails.

### Testing with spring-kafka-test
- Reusing one group id across test classes on a shared broker: committed offsets from an earlier class make the consumer skip your record.
- `getSingleRecord` fails if a previous test left extra records in the topic; isolate topics or drain first.
- Fixed `ports` collide when tests run in parallel forks; keep them random unless something outside the JVM must connect.
- The embedded broker is not the production broker: features like tiered storage, ACLs or a different Kafka version are untested; keep a few Testcontainers tests.

### Boot properties, security and observability
- A property put under `spring.kafka.consumer.properties` when it belongs to the producer is silently ignored: no error, no effect.
- `auto-offset-reset: latest` (Kafka's default) on a new group skips everything published before the first start.
- Observation on the template but not on the listener (or the reverse) breaks traces in the middle.
- SASL passwords inline in `sasl.jaas.config` in Git; always use placeholders.

- Related: [[kafka-producer]], [[kafka-consumer]], [[distributed-tracing]], [[esim-provisioning-platform]], [[circuit-breaker]], [[kafka-architecture]], [[message-queues-and-streams]], [[junit-and-mockito]], [[observability-three-pillars]], [[spring-boot-properties-and-profiles]]
