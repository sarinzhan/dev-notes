---
title: Spring for Apache Kafka
tags: [kafka, spring-kafka, spring-boot, messaging, reliability]
learned: 2026-12-17
---
## Кратко
Spring for Apache Kafka (`spring-kafka`) оборачивает клиенты Kafka в привычные для Spring приёмы: `KafkaTemplate` отправляет и возвращает `CompletableFuture`, а методы `@KafkaListener` работают в контейнерах слушателей, которые владеют consumer'ом, делают poll и коммитят offset'ы. Boot настраивает почти всё из `spring.kafka.*`. По умолчанию доставка **at-least-once**, поэтому обработчики должны быть [[idempotency|идемпотентными]]; ошибки обрабатываются один раз в `DefaultErrorHandler` контейнера (retry с back-off, затем dead-letter-топик), а транзакции Kafka дают exactly-once только для чтение → обработка → запись внутри Kafka. Актуальная ветка: 4.2.x (ноябрь 2026; клиенты Kafka 4.4, Spring Framework 7.1, Boot 4.2), только KRaft, без Spring Retry, Jackson 3 по умолчанию.

## Основное

![Путь записи: KafkaTemplate и ProducerFactory при отправке, контейнер слушателя и ConsumerFactory при приёме](assets/spring-kafka-send-receive-flow.png)

### Обзор и подключение
Spring for Apache Kafka (`spring-kafka`) оборачивает клиенты Kafka в привычные для Spring приёмы: `KafkaTemplate` для отправки («Producer: KafkaTemplate») и методы `@KafkaListener`, которые вызывают контейнеры слушателей (listener containers), для приёма («Consumer: @KafkaListener и контейнеры»). Spring Boot сам настраивает фабрики, template и `KafkaAdmin` из `spring.kafka.*`. Актуальная ветка — 4.2.x (GA в ноябре 2026, клиенты Kafka 4.4, Spring Framework 7.1, Boot 4.2); 4.x работает только с KRaft и отказалась от Spring Retry.

#### Версии
| spring-kafka | kafka-clients | Spring Framework | Spring Boot | Min Java |
|---|---|---|---|---|
| 4.2.x | 4.4.x | 7.1.x | 4.2.x | 17 |
| 4.1.x | 4.2.x | 7.0.x | 4.1.x | 17 |
| 4.0.x | 4.1.x | 7.0.x | 4.0.x | 17 |
| 3.3.x | 3.9.x | 6.2.x | 3.5.x | 17 |

- Версии лучше отдать Boot. Чтобы взять клиенты новее, чем управляет Boot, переопредели свойство `kafka.version`.

#### Что изменилось в 4.x
- **Только KRaft:** весь код ZooKeeper удалён, включая `EmbeddedKafkaBroker` ([[raft-explained]]).
- **Новый протокол ребаланса (KIP-848)** через `group.protocol=consumer`: партиции назначает брокер.
- **Share consumer'ы / Kafka Queues (KIP-932)** через `ShareKafkaListenerContainerFactory` (early access в 4.0, доработано в 4.1).
- **Spring Retry удалён:** retry и back-off используют встроенную поддержку retry из Spring Framework 7; `@RetryableTopic` теперь принимает собственную аннотацию Spring Kafka `@BackOff` («Обработка ошибок и retry-топики»).
- **Jackson 3** предпочитается, если он есть в classpath; JSON-классы для Jackson 2 помечены deprecated for removal («Сериализация и конвертация сообщений»).
- **DLQ для Kafka Streams (KIP-1034)** — обработчики исключений в 4.1 («Kafka Streams»).

#### Зависимости
- Boot 4: `spring-boot-starter-kafka` и `spring-boot-starter-kafka-test` (scope test). В Boot 3.x использовался обычный `org.springframework.kafka:spring-kafka`.
- Без Boot: `spring-kafka` и `spring-kafka-test`, затем сам объявляешь бины `ConsumerFactory`, `ConcurrentKafkaListenerContainerFactory`, `ProducerFactory` и `KafkaTemplate` и добавляешь `@EnableKafka`.
- Имя бина фабрики контейнеров по умолчанию — `kafkaListenerContainerFactory`; слушатель использует её, если в `containerFactory` не указана другая.

#### Топики как бины
- Бин `KafkaAdmin` при старте создаёт все бины `NewTopic` и добавляет партиции, если у существующего топика их меньше. Boot регистрирует `KafkaAdmin` сам.
- `TopicBuilder.name(..).partitions(n).replicas(r).config(k, v)`; `.compact()` для compacted-топиков; `KafkaAdmin.NewTopics` объявляет несколько сразу.
- Партиции можно только добавлять, уменьшить нельзя; добавление меняет отображение ключ → партиция ([[kafka-architecture]]).

| Опция `KafkaAdmin` | По умолчанию | Эффект |
|---|---|---|
| `fatalIfBrokerNotAvailable` | `false` | падать при старте, если брокер недоступен |
| `autoCreate` | `true` | создавать/менять топики при старте; `false` = вызывать `initialize()` самому |
| `modifyTopicConfigs` | `false` | приводить настройки существующих топиков к бинам |
| `operationTimeout` / `closeTimeout` | 30 s / 10 s | таймауты admin-вызовов и закрытия |

- В рантайме: `createOrModifyTopics(...)`, `describeTopics(...)`, `clusterId()`.

#### Пример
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
`KafkaTemplate` оборачивает producer из `ProducerFactory` и из каждого `send` возвращает `CompletableFuture<SendResult<K, V>>`. Он потокобезопасен, поэтому хватает одного template на одну конфигурацию producer'а. Future нужно обработать (залогировать, повторить или упасть), потому что сам `send` возвращается раньше, чем брокер что-то подтвердил. `RoutingKafkaTemplate` выбирает producer по топику, `ReplyingKafkaTemplate` делает request/reply поверх Kafka.

#### API KafkaTemplate
- `send(topic, value)`, `send(topic, key, value)`, `send(topic, partition, key, value)`, `send(topic, partition, timestamp, key, value)`, `send(ProducerRecord)`, `send(Message<?>)`.
- `sendDefault(...)` требует `setDefaultTopic(...)` (Boot: `spring.kafka.template.default-topic`).
- При `send(Message<?>)` маршрут берётся из заголовков: `KafkaHeaders.TOPIC`, `KEY`, `PARTITION`, `TIMESTAMP`.
- `partitionsFor(topic)`, `flush()`, `execute(ProducerCallback)` для прямого доступа к producer'у, `executeInTransaction(...)` для локальных транзакций («Транзакции и exactly-once»).

#### Обработка результата
- Неблокирующе: `whenComplete((result, ex) -> ...)`; `result.getRecordMetadata()` даёт топик, партицию, offset.
- Блокирующе: `send(...).get(10, SECONDS)`, когда вызывающему нужно знать результат (например, перед ответом на HTTP-запрос). Всегда передавай таймаут.
- Ошибки приходят как `KafkaProducerException`; `getFailedProducerRecord()` возвращает запись.
- Общий хук: `template.setProducerListener(...)` с `onSuccess` / `onError`. `LoggingProducerListener` по умолчанию логирует только ошибки.
- Retry, `acks`, идемпотентность и батчинг на стороне producer'а — обычные настройки клиента ([[kafka-producer]]); сам template ничего не повторяет.

#### ProducerFactory
- `DefaultKafkaProducerFactory` по умолчанию делит **один** потокобезопасный producer между всеми вызывающими.
- `setProducerPerThread(true)`: свой producer на поток; когда поток закончил, вызови `closeThreadBoundProducer()`.
- `setTransactionIdPrefix(...)` включает транзакции; producer'ы тогда кешируются по транзакциям.
- `updateConfigs(...)` / `removeConfig(...)` меняют настройки для producer'ов, созданных после этого; `addListener(...)` цепляется к созданию и закрытию producer'ов (на этом работают клиентские метрики Micrometer).

#### RoutingKafkaTemplate
- Сопоставляет `Pattern` имени топика с фабрикой producer'ов, побеждает первое совпадение; полезно, когда части топиков нужен другой сериализатор.
- Без транзакций, `execute`, `flush` и `metrics`.

#### Request/reply
- `ReplyingKafkaTemplate` добавляет к запросу заголовки `REPLY_TOPIC` и `CORRELATION_ID` и завершает `RequestReplyFuture`, когда подходящий ответ приходит в контейнер ответов, который ты передаёшь.
- Серверная сторона — обычный слушатель с `@SendTo` (без значения = ответить в топик из заголовка `REPLY_TOPIC`).
- Дай каждому инстансу свою группу ответов (или свои партиции ответов); иначе твой ответ прочитает другой инстанс, а future уйдёт в таймаут.
- `AggregatingReplyingKafkaTemplate` собирает ответы от нескольких consumer'ов (scatter-gather), пока стратегия освобождения (release strategy) не скажет «готово».
- Request/reply поверх лога добавляет задержку и связность; для по-настоящему синхронных вызовов лучше HTTP/gRPC ([[message-queues-and-streams]]).

#### Пример
```java
@Service
@RequiredArgsConstructor
@Slf4j
public class ActivationPublisher {
    private final KafkaTemplate<String, ActivationRequested> template;

    public void publish(ActivationRequested evt) {
        template.send("esim.activation", evt.iccid(), evt)   // ключ = ICCID сохраняет порядок событий одной SIM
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

// настройка request/reply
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

### Consumer: @KafkaListener и контейнеры
`@KafkaListener` работает в контейнере слушателя, который владеет `KafkaConsumer`, делает poll в своём потоке, вызывает твой метод и коммитит offset'ы. N потоков-consumer'ов (`concurrency`) владеют каждый частью партиций группы. Offset'ы коммитятся после обработки записи (или пакета), поэтому падение посреди обработки означает доставку **at-least-once**, и обработчик должен быть [[idempotency|идемпотентным]]. Ошибки обрабатываются один раз в обработчике ошибок контейнера («Обработка ошибок и retry-топики»), а не через try/catch внутри слушателя.

#### Контейнеры, параллелизм, партиции
| Контейнер | Применение |
|---|---|
| `KafkaMessageListenerContainer` | один consumer, один поток, все назначенные партиции |
| `ConcurrentMessageListenerContainer` | `concurrency` дочерних контейнеров, партиции распределены между ними |
| `ShareKafkaMessageListenerContainer` | consumer share-группы (Kafka Queues, KIP-932), без владения партициями |

- Партицией владеет ровно один consumer в группе, поэтому при `concurrency` больше числа партиций часть потоков простаивает ([[kafka-architecture]]).
- Порядок есть только внутри партиции: задавай ключ сообщений по id агрегата («Producer: KafkaTemplate»).
- Одинаковый `groupId` → работа делится; разный `groupId` → каждая группа получает каждую запись.

```anim
kafka-consumer-group
```

#### Атрибуты @KafkaListener
| Атрибут | Назначение |
|---|---|
| `id` | id контейнера; он же `group.id`, если не задан `idIsGroup = false` или `groupId` |
| `topics` / `topicPattern` / `topicPartitions` | имена, regex или явные партиции с начальными offset'ами (`@TopicPartition`, `@PartitionOffset`) |
| `groupId`, `concurrency`, `containerFactory` | переопределяют значения фабрики |
| `autoStartup`, `batch` | запуск позже через реестр; включить/выключить пакетный режим |
| `filter`, `errorHandler` | имена бинов `RecordFilterStrategy` / `KafkaListenerErrorHandler` |
| `properties`, `clientIdPrefix`, `info` | переопределения consumer'а (`"max.poll.records:100"`), префикс `client.id`, значение в `KafkaHeaders.LISTENER_INFO` |

- Все атрибуты принимают плейсхолдеры `${...}` и SpEL `#{...}`; `__listener` — бин, в котором объявлен метод.
- `@KafkaListener` на классе + методы `@KafkaHandler` диспетчеризуются по типу payload; `@KafkaHandler(isDefault = true)` ловит остальное.
- Параметры метода: сконвертированный payload, `ConsumerRecord`, `Message<?>`, `@Payload`, `@Header(KafkaHeaders.RECEIVED_KEY / RECEIVED_PARTITION / OFFSET / RECEIVED_TIMESTAMP / GROUP_ID)`, `@Headers Map`, `Acknowledgment`, `Consumer`. Пакетный режим: `List<T>`, `List<ConsumerRecord>`, `ConsumerRecords`. `@Valid` на payload + валидатор, зарегистрированный через `KafkaListenerConfigurer`.
- Контейнеры, собранные вручную, принимают интерфейс слушателя: `MessageListener`, `AcknowledgingMessageListener`, `ConsumerAware...` и варианты `BatchMessageListener`. Никогда не вызывай `poll()`, `commit*` или `wakeup()` на переданном `Consumer`.

#### Режимы подтверждения
| `AckMode` | Коммит когда |
|---|---|
| `BATCH` (по умолчанию) | обработаны все записи из одного `poll()` |
| `RECORD` | после каждой записи |
| `TIME` / `COUNT` / `COUNT_TIME` | пакет обработан и достигнут `ackTime` / `ackCount` |
| `MANUAL` | вызван `ack.acknowledge()`; ставится в очередь, коммит в конце пакета poll |
| `MANUAL_IMMEDIATE` | вызван `ack.acknowledge()`, коммит сразу |
- Spring выставляет `enable.auto.commit` в `false`; коммитами владеет контейнер.
- `MANUAL_IMMEDIATE` после записи в БД всё равно даёт повторную доставку при «БД закоммитилась, коммит offset'а упал»: дедупликация живёт в БД ([[idempotency]]).
- `ack.nack(Duration)` (в пакете: `nack(index, sleep)`) делает seek назад и повторно доставляет после паузы. `asyncAcks = true` разрешает подтверждения не по порядку с `MANUAL`; коммитятся только непрерывные offset'ы.
- `RecordFilterStrategy`, вернувшая `true`, отбрасывает запись до слушателя; `setAckDiscarded(true)` всё равно её коммитит.

#### Ребаланс, цикл poll, seek
- `max.poll.interval.ms` (5 мин) ограничивает время между poll, `max.poll.records` (500) — размер пакета. Медленные пакеты приводят к исключению из группы, ребалансу и повторной обработке того же пакета: **шторм ребалансов** (rebalance storm). Уменьши `max.poll.records` или ускорь обработку.
- Классический протокол: `partition.assignment.strategy` на клиенте (`CooperativeStickyAssignor` избегает stop-the-world отзыва партиций), `group.instance.id` для статического членства. KIP-848: `group.protocol=consumer`, назначает брокер, а настройка стратегии игнорируется.
- `ConsumerAwareRebalanceListener` (`onPartitionsRevokedBeforeCommit` / `AfterCommit`, `onPartitionsAssigned`, `onPartitionsLost`) через `containerProperties.setConsumerRebalanceListener(...)`.
- Наследуйся от `AbstractConsumerSeekAware`, чтобы делать seek при назначении партиций или позже из любого потока: `seekToBeginning`, `seekToEnd`, `seekToTimestamp`, `seekRelative`, `seek(topic, partition, Function)`. Подходит для инструментов replay.

#### Жизненный цикл и share consumer'ы
- Контейнеры из аннотаций — не бины: используй `KafkaListenerEndpointRegistry.getListenerContainer(id)` для `pause()`, `resume()`, `stop()`; `pausePartition(tp)` для одной партиции. Пауза действует перед следующим poll и оставляет consumer в группе.
- События: `ListenerContainerIdleEvent` (задай `idleEventInterval`), `NonResponsiveConsumerEvent`, `ConsumerStartedEvent`, `ConsumerStoppedEvent`.
- Share-группы: много consumer'ов читают одни и те же партиции, каждая запись подтверждается как `ACCEPT`, `RELEASE` (повторная доставка) или `REJECT` через `ShareAcknowledgment`. Нужны `ShareKafkaListenerContainerFactory` + `DefaultShareConsumerFactory` и включённые share-группы на брокере. Порядок не гарантируется.

#### Пример
```java
@Configuration
public class KafkaConsumerConfig {

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, ActivationRequested> kafkaListenerContainerFactory(
            ConsumerFactory<String, ActivationRequested> cf, DefaultErrorHandler errorHandler) {
        var f = new ConcurrentKafkaListenerContainerFactory<String, ActivationRequested>();
        f.setConsumerFactory(cf);
        f.setCommonErrorHandler(errorHandler);            // см. «Обработка ошибок» ниже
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
        provisioning.activate(evt);   // @Transactional: вставка в processed_events + бизнес-запись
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

### Сериализация и конвертация сообщений
Классы Kafka `Serializer`/`Deserializer` превращают байты в объекты внутри клиента; конвертеры сообщений Spring превращают уже десериализованное значение (обычно `String` или `byte[]`) в тип, который объявлен в методе слушателя. В 4.x по умолчанию используются классы для Jackson 3 (`JacksonJsonSerializer`, `JacksonJsonDeserializer`, …), а классы для Jackson 2 помечены deprecated for removal. Всегда оборачивай настоящий десериализатор в `ErrorHandlingDeserializer`, иначе одна битая запись навсегда блокирует партицию.

#### Классы Jackson 3 и Jackson 2
| Jackson 3 (4.x, предпочтительно) | Jackson 2 (deprecated) |
|---|---|
| `JacksonJsonSerializer` / `JacksonJsonDeserializer` | `JsonSerializer` / `JsonDeserializer` |
| `JacksonJsonSerde` | `JsonSerde` |
| `DefaultJacksonJavaTypeMapper` | `DefaultJackson2JavaTypeMapper` |
| `JsonKafkaHeaderMapper` | `DefaultKafkaHeaderMapper` |
| `JacksonJsonMessageConverter` / `StringJacksonJsonMessageConverter` | `JsonMessageConverter` / `StringJsonMessageConverter` |

- Классы для Jackson 3 принимают `tools.jackson.databind.json.JsonMapper` вместо `ObjectMapper`.

#### JSON-свойства
| Свойство | Сторона | Смысл |
|---|---|---|
| `spring.json.add.type.headers` | сериализатор | добавлять заголовки `__TypeId__` (по умолчанию `true`) |
| `spring.json.type.mapping` | обе | соответствие токен ↔ класс (`activation:kg.beeline.esim.events.ActivationRequested`), чтобы producer и consumer могли использовать разные классы |
| `spring.json.trusted.packages` | десериализатор | пакеты, разрешённые для десериализации по заголовку типа; `*` доверяет всем |
| `spring.json.use.type.headers` | десериализатор | учитывать заголовки типа (по умолчанию `true`) |
| `spring.json.value.default.type` / `key.default.type` | десериализатор | тип по умолчанию, если заголовка нет |
| `spring.json.remove.type.headers` | десериализатор | удалять заголовки типа после использования (по умолчанию `true`) |

- Свойства настраивают десериализаторы, которые Kafka создаёт по имени класса. Если передаёшь **экземпляры** сериализаторов в конструктор фабрики, настраивай их в коде; свойства фабрики для этих экземпляров тогда игнорируются.
- Заголовки типа несут имена Java-классов: между сервисами лучше токены `type.mapping` или `use.type.headers=false` + тип по умолчанию, чтобы переименование пакета не ломало consumer'ов ([[message-schema-evolution]]).

#### ErrorHandlingDeserializer
- Десериализация происходит внутри `poll()`, до слушателя. Запись, которая не десериализуется, заставляет consumer бросать исключение на каждом poll, и он никогда её не проходит.
- `ErrorHandlingDeserializer` оборачивает делегата (`spring.deserializer.key.delegate.class` / `value.delegate.class`), перехватывает ошибку и отдаёт контейнеру запись со значением `null` и исключением в заголовке.
- Обработчик ошибок считает `DeserializationException` неповторяемой и отправляет сырые байты в recoverer / DLT («Обработка ошибок и retry-топики»).

#### Другие сериализаторы
- `DelegatingByTopicSerializer` / `DelegatingByTopicDeserializer`: serde по шаблону топика.
- `DelegatingByTypeSerializer`: сериализатор по классу payload (удобно для DLT-template, который шлёт и POJO, и `byte[]`).
- `ToStringSerializer` / `ParseStringDeserializer`: текстовое представление любого объекта.
- `RetryingDeserializer`: повторяет делегата, который падает временно (запросы к schema registry).

#### Конвертация сообщений в слушателях
- При `StringDeserializer` или `ByteArrayDeserializer` на consumer'е задай `factory.setRecordMessageConverter(new StringJacksonJsonMessageConverter())`; целевой тип берётся из сигнатуры метода. Одна фабрика consumer'ов тогда обслуживает слушателей с разными типами payload.
- Пакетные слушатели: `new BatchMessagingMessageConverter(new StringJacksonJsonMessageConverter())`.
- `JacksonProjectingMessageConverter` привязывает payload к интерфейсам-проекциям Spring Data (прочитать несколько полей без полного класса).

#### Заголовки
- `KafkaHeaderMapper` отображает Spring `MessageHeaders` ↔ заголовки записи Kafka. `JsonKafkaHeaderMapper` (по умолчанию при наличии Jackson) пишет значения не-`String` как JSON, сохраняет их типы в `spring_json_header_types`, а на входе восстанавливает только доверенные типы. `SimpleKafkaHeaderMapper` отображает только сырые `byte[]`.

#### Пример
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

### Обработка ошибок и retry-топики
`DefaultErrorHandler` контейнера повторяет упавшую запись на месте с `BackOff`, затем отдаёт её `ConsumerRecordRecoverer` (по умолчанию — лог, или `DeadLetterPublishingRecoverer` для DLT). Повторы на месте блокируют партицию, поэтому долгие или медленные повторы выносят в неблокирующие retry-топики (`@RetryableTopic`). Ошибки, которые никогда не пройдут (десериализация, валидация), пропускают повторы и сразу идут в recoverer. Идеи DLQ описаны в [[dead-letter-queues-and-retries]]; эта часть — API Spring Kafka.

#### Где обрабатываются ошибки
- **Уровень слушателя:** `KafkaListenerErrorHandler` (`@KafkaListener(errorHandler = "bean")`) может вернуть запасное значение или пробросить исключение; в основном для ответов `@SendTo`.
- **Уровень контейнера:** `CommonErrorHandler` через `factory.setCommonErrorHandler(...)`; один обработчик для обычных и пакетных слушателей. Boot сам подключает единственный бин `CommonErrorHandler`.

#### DefaultErrorHandler
- При ошибке делает seek назад на упавшую запись и остаток poll; они придут снова на следующем poll. Партиция ждёт, пока идут повторы.
- Когда back-off исчерпан, запускается recoverer, и offset восстановленной записи коммитится (`ackAfterHandle`, по умолчанию `true`).
- Back-off'ы из `org.springframework.util.backoff`: `FixedBackOff(interval, maxAttempts)`, `ExponentialBackOff` (ограничение `maxElapsedTime`), `ExponentialBackOffWithMaxRetries` (ограничение по попыткам).
- `setBackOffFunction((record, ex) -> ...)` выбирает back-off по записи или исключению; `setSeekAfterError(false)` повторяет внутри того же poll.
- По умолчанию не повторяются: `DeserializationException`, `MessageConversionException`, `ConversionException`, `MethodArgumentResolutionException`, `NoSuchMethodException`, `ClassCastException`. Настраивается через `addNotRetryableExceptions(...)`, `addRetryableExceptions(...)` или `defaultFalse()`, чтобы повторять только перечисленное.
- Держи `max.poll.interval.ms` больше суммарного back-off, иначе повторяющий consumer вылетит из группы («Consumer: @KafkaListener и контейнеры»).

#### Пакетные слушатели
- Брось `BatchListenerFailedException("msg", ex, index)` (или передай упавшую запись): записи до индекса коммитятся, повторы начинаются с упавшей, в recoverer уходит только она.
- Любое другое исключение повторяет весь пакет, затем восстанавливает каждую запись.

#### DeadLetterPublishingRecoverer
- Цель по умолчанию: `<topic>-dlt`, **та же партиция**, поэтому в DLT должно быть не меньше партиций; иначе задай resolver, возвращающий `new TopicPartition(rec.topic() + ".DLT", -1)` (`-1` — партицию выберет Kafka).
- Добавляет заголовки `kafka_dlt-exception-fqcn`, `-exception-message`, `-exception-stacktrace`, `-original-topic`, `-original-partition`, `-original-offset`, `-original-timestamp`, `-original-consumer-group`.
- Для ошибок `ErrorHandlingDeserializer` публикует исходные сырые байты: template нужен `ByteArraySerializer` или `DelegatingByTypeSerializer` («Сериализация и конвертация сообщений»). `Map<Class<?>, KafkaOperations>` выбирает template по типу значения.

#### Неблокирующие повторы: @RetryableTopic
- Упавшая запись пересылается в retry-топик и читается снова после задержки; основной топик продолжает течь. Порядок внутри ключа теряется, обработчик должен это переносить ([[idempotency]]).
- 4.x: атрибут называется `backOff` и принимает собственную `@BackOff` из Spring Kafka (заменила `@Backoff` из Spring Retry). Строковые атрибуты принимают длительности (`"500ms"`, `"2s"`), плейсхолдеры и SpEL.
- Топики по умолчанию: `payments-retry-0`, `payments-retry-1`, … и `payments-dlt`; при фиксированном back-off используется один топик `-retry`. Метод `@DltHandler` в том же классе обрабатывает DLT.
- Включается через `@EnableKafkaRetryTopic` или наследование от `RetryTopicConfigurationSupport` для глобальных настроек; Boot: `spring.kafka.retry.topic.*`. Программный вариант: `RetryTopicConfigurationBuilder`.

| Опция | Значения |
|---|---|
| `dltStrategy` | `ALWAYS_RETRY_ON_ERROR` (по умолчанию), `FAIL_ON_ERROR`, `NO_DLT` |
| `sameIntervalTopicReuseStrategy` | `SINGLE_TOPIC` (по умолчанию), `MULTIPLE_TOPICS` |
| `topicSuffixingStrategy` | `SUFFIX_WITH_INDEX_VALUE` (по умолчанию), `SUFFIX_WITH_DELAY_VALUE` |
| `include` / `exclude` | исключения, которые запускают / не запускают повтор |
| `numPartitions`, `replicationFactor` | для автоматически создаваемых retry-топиков |

#### Остановка вместо пропуска
- `CommonContainerStoppingErrorHandler` останавливает контейнер после неисправимой ошибки (когда пропустить запись хуже, чем остановиться). `CommonDelegatingErrorHandler` направляет типы исключений в разные обработчики.

#### Пример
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
        attempts = "4",                                    // 1 исходная + 3 повтора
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

### Транзакции и exactly-once
`transactionIdPrefix` на фабрике producer'ов заставляет каждую отправку через `KafkaTemplate` идти в транзакции Kafka и позволяет контейнеру слушателя добавить в эту транзакцию прочитанные offset'ы. Это даёт exactly-once для **чтение → обработка → запись внутри Kafka**. Запись в базу данных в неё не входит: Kafka + БД — это порядок по принципу best-effort, поэтому consumer'ы остаются идемпотентными, а для «изменение в БД и событие вместе» по-прежнему нужен [[outbox-pattern]]. Теория: [[exactly-once-myth]], [[delivery-guarantees]].

#### Как включить
- Boot: `spring.kafka.producer.transaction-id-prefix: tx-`. Boot тогда создаёт `KafkaTransactionManager` и подключает его к фабрике контейнеров по умолчанию.
- Без Boot: `pf.setTransactionIdPrefix("tx-")` и `factory.getContainerProperties().setKafkaAwareTransactionManager(new KafkaTransactionManager<>(pf))`.
- Нижестоящие consumer'ы должны использовать `isolation.level=read_committed`, иначе они видят и записи из отменённых транзакций.

#### Три способа запустить транзакцию
| Способ | Как | Заметки |
|---|---|---|
| Управляет контейнер | контейнер начинает транзакцию вокруг слушателя | прочитанные offset'ы идут в транзакцию; исключение откатывает и отправки, и offset'ы |
| Декларативно | `@Transactional("kafkaTransactionManager")` на методе, который вызывает `template.send` | для кода, который только отправляет |
| Локально | `template.executeInTransaction(ops -> { ops.send(...); return true; })` | коммит при возврате, abort при исключении, внешнюю транзакцию игнорирует |

#### Что происходит при откате
- Отправки отменяются (невидимы для читателей с `read_committed`), offset не коммитится.
- `AfterRollbackProcessor` (по умолчанию `DefaultAfterRollbackProcessor`) делает seek партиций назад и, как `DefaultErrorHandler`, может восстановить запись (например, отправить в DLT) после N попыток. При включённых транзакциях он берёт на себя роль повторов из обработчика ошибок («Обработка ошибок и retry-топики»).

#### Правила и оговорки
- `transactional.id` = префикс + суффикс; producer'ы в пуле. Для транзакций только на отправку каждому инстансу приложения нужен **уникальный префикс**, иначе инстансы «фенсят» producer'ы друг друга.
- Нетранзакционная отправка через транзакционный template бросает исключение, если не задан `setAllowNonTransactional(true)`.
- Поддерживается только режим EOS V2: один producer на поток контейнера безопасно обслуживает все его партиции (fencing по метаданным consumer group).
- Kafka + база данных: поставь `@Transactional` (менеджер JDBC/JPA) на сервис, который вызывает слушатель. Он коммитится первым, затем контейнер коммитит транзакцию Kafka. Если коммит Kafka упадёт после коммита БД, запись придёт снова: это не XA, делай запись в БД идемпотентной ([[idempotency]], [[spring-transactional]]).
- `ChainedKafkaTransactionManager` устарел; не строй на нём новый код.
- Транзакции стоят задержки (лишние запросы к координатору транзакций) и маркеров в логе; используй их там, где дубликаты ниже по потоку действительно проблема.

#### Пример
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

    // прочитанный offset и отправленная запись коммитятся или отменяются вместе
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
            return true;   // все отчёты видны вместе или ни одного
        });
    }
}
```

### Kafka Streams
Kafka Streams — это библиотека (не кластер), которая строит топологию обработки из операций `KStream`/`KTable`, хранит состояние в локальных хранилищах RocksDB с changelog-топиками за ними и масштабируется по партициям, как consumer group. `@EnableKafkaStreams` регистрирует `StreamsBuilderFactoryBean`: топологию объявляешь бинами `KStream`, Spring собирает её и запускает/останавливает экземпляр `KafkaStreams` вместе с контекстом приложения. Добавь `org.apache.kafka:kafka-streams` в classpath.

#### Понятия по абзацу на каждое
- **KStream** — поток событий (каждая запись — факт); **KTable** — changelog-представление (последнее значение по ключу); **GlobalKTable** полностью реплицируется на каждый инстанс для join'ов без ко-партиционирования.
- `application.id` — это id consumer group и префикс внутренних топиков (repartition, changelog). Если его поменять, обработка начнётся с нуля.
- Операции с состоянием (`count`, `aggregate`, join'ы, окна) пишут в хранилища состояния (state stores); `groupBy` по новому ключу создаёт repartition-топик. Параллелизм = число входных партиций (задач).
- `processing.guarantee=exactly_once_v2` делает чтение → обновление состояния → запись атомарными с помощью транзакций Kafka («Транзакции и exactly-once»).

#### Настройка в Spring
- Бин `KafkaStreamsConfiguration` с именем `KafkaStreamsDefaultConfiguration.DEFAULT_STREAMS_CONFIG_BEAN_NAME` с `application.id`, `bootstrap.servers` и serde по умолчанию. Boot собирает его из `spring.kafka.streams.*`; `application-id` по умолчанию равен `spring.application.name`.
- Бины топологии принимают параметр `StreamsBuilder` и возвращают исходный `KStream`.

#### Хуки StreamsBuilderFactoryBean
- `setStreamsUncaughtExceptionHandler(...)`: заменить поток, остановить клиент или остановить всё приложение.
- `setStateListener(...)`, `setKafkaStreamsCustomizer(...)`, `setInfrastructureCustomizer(...)`.
- `getKafkaStreams()` возвращает работающий экземпляр (interactive queries); `KafkaStreamsInteractiveQueryService` оборачивает запросы к state store с повторами.
- `setCleanupConfig(new CleanupConfig(true, false))` вызывает `cleanUp()` (стирает локальное состояние) при старте и/или остановке.
- Саму фабрику внедряй по имени `&defaultKafkaStreamsBuilder` (`&` просит FactoryBean, а не её продукт).

#### Serde и помощники
- `JacksonJsonSerde<T>` для JSON-значений (Jackson 3; `JsonSerde` — устаревшая форма для Jackson 2, «Сериализация и конвертация сообщений»).
- `HeaderEnricherProcessor` добавляет заголовки, вычисленные через SpEL; `MessagingProcessor` / `MessagingFunction` позволяют функции в стиле Spring Integration участвовать в топологии.

#### Обработка ошибок
| Обработчик | Когда |
|---|---|
| `RecoveringDeserializationExceptionHandler` | запись не десериализуется; отправить её в DLT через `DeadLetterPublishingRecoverer` |
| `RecoveringProcessingExceptionHandler` (4.1+) | процессор бросил исключение при обработке записи |
| `RecoveringProductionExceptionHandler` (4.1+) | не удалась запись результата |

- В 4.1+ они согласованы с родным DLQ в Kafka Streams (KIP-1034, Kafka 4.2+). Бин recoverer задаётся через свойства Streams, например `spring.deserialization.recoverer`.
- Без обработчика по умолчанию ошибка десериализации роняет поток stream: одна отравленная запись останавливает приложение.

#### Пример
```java
@Configuration
@EnableKafkaStreams
public class UsageStreamsConfig {

    @Bean(name = KafkaStreamsDefaultConfiguration.DEFAULT_STREAMS_CONFIG_BEAN_NAME)
    public KafkaStreamsConfiguration streamsConfig() {   // Boot собирает это из spring.kafka.streams.*
        return new KafkaStreamsConfiguration(Map.of(
                StreamsConfig.APPLICATION_ID_CONFIG, "usage-per-subscriber",
                StreamsConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092",
                StreamsConfig.PROCESSING_GUARANTEE_CONFIG, StreamsConfig.EXACTLY_ONCE_V2,
                StreamsConfig.DEFAULT_KEY_SERDE_CLASS_CONFIG, Serdes.String().getClass(),
                StreamsConfig.DEFAULT_VALUE_SERDE_CLASS_CONFIG, Serdes.Long().getClass()));
    }

    // суммарные МБ на абонента в окнах по 1 часу
    @Bean
    public KStream<String, Long> usagePerHour(StreamsBuilder builder) {
        KStream<String, Long> usage = builder.stream("usage.mb");   // ключ = MSISDN, значение = МБ
        usage.groupByKey()
             .windowedBy(TimeWindows.ofSizeWithNoGrace(Duration.ofHours(1)))
             .reduce(Long::sum, Materialized.as("usage-hourly"))
             .toStream((windowedKey, mb) -> windowedKey.key() + "@" + windowedKey.window().startTime())
             .to("usage.hourly", Produced.with(Serdes.String(), Serdes.Long()));
        return usage;
    }
}
```

### Тестирование со spring-kafka-test
`spring-kafka-test` даёт KRaft-брокер внутри процесса (`EmbeddedKafkaKraftBroker`), аннотацию `@EmbeddedKafka` для JUnit 5 и тестов Spring, а также помощники в `KafkaTestUtils` и `ContainerTestUtils`. Адрес брокера попадает в `spring.kafka.bootstrap-servers`, поэтому клиенты Boot подключаются без дополнительной настройки. Эта часть — инструменты; как проектировать асинхронные тесты (Awaitility, управление временем, embedded против Testcontainers) — в [[testing-async-and-kafka-flows]].

#### Что изменилось в 4.x
- Брокеры на ZooKeeper и поддержка JUnit 4 удалены.
- 4.2 также подтягивает test fixtures из kafka-clients и BouncyCastle, которые нужны встроенному брокеру Kafka 4.4.

#### Атрибуты @EmbeddedKafka
| Атрибут | Назначение |
|---|---|
| `count` | число брокеров (по умолчанию 1) |
| `partitions` | партиций на топик (по умолчанию 2) |
| `topics` | топики для создания; плейсхолдеры разрешены |
| `brokerProperties` / `brokerPropertiesLocation` | настройки брокера строками `key=value` или файлом properties |
| `bootstrapServersProperty` | свойство, куда пишется список брокеров (по умолчанию `spring.kafka.bootstrap-servers`) |
| `ports` | фиксированные порты вместо случайных |

#### KafkaTestUtils
| Метод | Применение |
|---|---|
| `consumerProps(group, autoCommit, broker)` | настройки consumer'а для встроенного брокера; ставит `auto.offset.reset=earliest` |
| `producerProps(broker)` | настройки producer'а для встроенного брокера |
| `getSingleRecord(consumer, topic)` | делает poll и проверяет, что запись ровно одна |
| `getRecords(consumer[, Duration])` | забирает все доступные записи |
| `getCurrentOffset(...)`, `getEndOffsets(...)` | проверки offset'ов |
| `getPropertyValue(obj, "a.b.c")` | читает вложенные приватные поля (настройки контейнера) |

#### Ожидание назначения партиций
- Слушатель, ещё не получивший партиции, пропускает записи, отправленные при `latest`. Перед отправкой пройди по `registry.getListenerContainers()` и вызови `ContainerTestUtils.waitForAssignment(container, broker.getPartitionsPerTopic())`.
- При `auto-offset-reset=earliest` и ожидании побочного эффекта это часто не нужно ([[testing-async-and-kafka-flows]]).

#### Один брокер на весь прогон
- `spring.kafka.global.embedded.enabled=true` (в `junit-platform.properties` или системным свойством) запускает один брокер на весь план тестов через `GlobalEmbeddedKafkaTestExecutionListener`. Не смешивай его с `@EmbeddedKafka` на уровне класса в одном прогоне.
- С общим брокером используй уникальные топики или group id на каждый тестовый класс, чтобы состояние не протекало.

#### Без брокера
- `MockConsumerFactory` / `MockProducerFactory` оборачивают `MockConsumer` / `MockProducer` из Kafka для unit-тестов.
- С настоящим образом брокера: [[testcontainers]] `KafkaContainer` + `@ServiceConnection` из Boot; стартует медленнее, но ловит различия версий брокера и конфигурации.

#### Пример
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

### Свойства Boot, безопасность и наблюдаемость
В Spring Boot почти вся настройка Kafka — это свойства `spring.kafka.*`: общие наверху, затем группы `producer`, `consumer`, `listener`, `admin`, `template`, `streams` и `retry.topic`. Всё, для чего у Boot нет ключа, кладётся в `.properties.*` и передаётся клиенту без изменений. Безопасность — обычные настройки клиента Kafka (SASL/SSL), а наблюдаемость — Micrometer: observations для трассировки, таймеры длительности отправки и слушателя, родные метрики клиента.

#### Справочник свойств (основные)
| Свойство | Назначение |
|---|---|
| `spring.kafka.bootstrap-servers`, `client-id` | список брокеров и префикс client id для всех клиентов |
| `spring.kafka.properties.*` | любое свойство Kafka для всех клиентов |
| `producer.key-serializer` / `value-serializer` | сериализаторы producer'а («Сериализация и конвертация сообщений») |
| `producer.acks`, `producer.retries` | `all` / `1` / `0`; повторы producer'а ([[kafka-producer]]) |
| `producer.batch-size` / `buffer-memory` / `compression-type` | настройка пропускной способности |
| `producer.transaction-id-prefix` | включает транзакции («Транзакции и exactly-once») |
| `consumer.group-id`, `auto-offset-reset` | группа по умолчанию; `earliest` / `latest` / `none` |
| `consumer.key-deserializer` / `value-deserializer` | десериализаторы consumer'а |
| `consumer.max-poll-records`, `isolation-level` | размер пакета; `read_committed` / `read_uncommitted` |
| `listener.type`, `ack-mode`, `concurrency` | `single` / `batch`; режим коммита; потоков на контейнер («Consumer: @KafkaListener и контейнеры») |
| `listener.poll-timeout`, `auto-startup`, `immediate-stop` | таймаут `poll()`; старт вместе с контекстом; остановка после текущей записи, а не пакета |
| `listener.missing-topics-fatal` | падать при старте, если топиков нет (по умолчанию `false`) |
| `admin.auto-create` / `fail-fast` | поведение `KafkaAdmin` («Обзор и подключение») |
| `template.default-topic` | топик для `sendDefault` |
| `streams.application-id` / `state-dir` / `replication-factor` | Kafka Streams («Kafka Streams») |
| `retry.topic.enabled` / `attempts` / `backoff.*` | неблокирующие повторы на уровне Boot («Обработка ошибок и retry-топики») |

- `spring.kafka.(producer|consumer|admin|streams).properties.*` доходят только до клиента этого типа.

#### Безопасность
- `spring.kafka.security.protocol` (`SASL_SSL`, `SSL`), `spring.kafka.ssl.*` для trust/key store, настройки SASL в `properties` (`sasl.mechanism`, `sasl.jaas.config`).
- `spring.kafka.ssl.bundle` указывает на SSL bundle из Spring Boot вместо отдельных настроек хранилищ.
- Секреты берутся из переменных окружения или хранилища секретов, никогда из YAML в репозитории ([[secrets-management]]).
- Ограничивай JSON-заголовки типа через `spring.json.trusted.packages`; никогда не ставь `*` для топиков с недоверенными producer'ами.

#### Наблюдаемость (Micrometer)
- **Observations / трассировка:** `spring.kafka.template.observation-enabled=true` и `spring.kafka.listener.observation-enabled=true` (или `setObservationEnabled(true)` в коде). Контекст трассировки едет в заголовках записи, поэтому trace продолжается от producer'а до consumer'а ([[distributed-tracing]]). Имена и теги настраиваются через `KafkaTemplateObservationConvention` / `KafkaListenerObservationConvention`.
- **Таймеры** (когда observation выключен): `spring.kafka.template` и `spring.kafka.listener` записывают длительность отправки и слушателя с тегами имени и результата.
- **Метрики клиента:** Boot привязывает родные метрики клиента Kafka через `MicrometerProducerListener` / `MicrometerConsumerListener` на фабриках; алертить стоит на lag consumer'а (`records-lag-max`).
- **Здоровье consumer'ов:** обычные хуки для алертов — `ListenerContainerIdleEvent` и `NonResponsiveConsumerEvent`; `KafkaListenerEndpointRegistry` показывает, какие контейнеры работают.

#### Пример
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

## Подводные камни

### Обзор и подключение
- BOM от Boot 3 вместе со spring-kafka 4 (или наоборот) даёт `NoSuchMethodError` при старте; обновляй Boot и spring-kafka вместе.
- Бинам `NewTopic` в проде нужно право создавать топики; во многих кластерах это запрещено, поэтому там ставь `spring.kafka.admin.auto-create=false` и создавай топики через инфраструктурный код.
- Добавление партиций в топик с ключами ломает порядок по ключу для записей, которые уже в пути.
- Код, который импортирует `org.springframework.retry` или старую `@Backoff`, на 4.x не компилируется.

### Producer: KafkaTemplate
- `send(...)` по принципу fire-and-forget с проигнорированной future: при недоступном брокере события молча теряются. Как минимум логируй ошибку, а если событие терять нельзя — используй [[outbox-pattern]].
- Отправка внутри транзакции БД не атомарна с коммитом: БД может откатиться, когда событие уже ушло ([[spring-transactional]]).
- `get()` без таймаута блокирует навсегда при больших `max.block.ms` и таймаутах доставки.
- Транзакционный template бросает исключение на отправку вне транзакции, если не задан `setAllowNonTransactional(true)`.

### Consumer: @KafkaListener и контейнеры
- Слушатель с [[spring-transactional|@Transactional]] **не** делает коммит offset'а транзакционным вместе с БД: БД коммитится, коммит offset'а падает, запись приходит снова («Транзакции и exactly-once»).
- Перехват всех исключений внутри слушателя прячет ошибки от обработчика ошибок: ни retry, ни DLT, тихая потеря данных.
- `concurrency` больше числа партиций тратит потоки впустую; добавлять инстансы сверх этого тоже бесполезно.
- Вызов `ack.acknowledge()` при режиме `BATCH` по умолчанию бросает исключение: ручные подтверждения требуют режима `MANUAL*`.

### Сериализация и конвертация сообщений
- Не задан `spring.json.trusted.packages`: каждая типизированная запись падает как ошибка десериализации. Значение `*` на топиках с недоверенными producer'ами позволяет им выбирать, какой класс ты создашь.
- Нет `ErrorHandlingDeserializer`: одна отравленная (poison) запись останавливает партицию и заваливает логи.
- Заданы и свойства фабрики, и экземпляры сериализаторов — а потом вопрос, почему свойства не действуют.
- После перехода на 4.x устаревший `JsonDeserializer` ещё работает, но имена классов в YAML нужно поменять до релиза, где его удалят.

### Обработка ошибок и retry-топики
- Долгие блокирующие back-off'ы задерживают все записи за упавшей в этой партиции; для «повторить через минуты» используй `@RetryableTopic`.
- В DLT меньше партиций, чем в исходном топике: resolver по умолчанию пишет в несуществующую партицию, и восстановление падает.
- DLT никто не читает: настрой алерт на его lag и сделай инструмент replay, иначе DLT — просто более медленный способ потерять данные.
- Повторять ошибку валидации 10 раз с back-off — тратить время и задерживать партицию; пометь её как неповторяемую.

### Транзакции и exactly-once
- Consumer'ы с `read_uncommitted` по умолчанию читают отменённые записи: транзакция им ничего не даёт.
- Одинаковый `transaction-id-prefix` на всех репликах при транзакциях только на отправку: шквал `ProducerFencedException`.
- Ожидание, что `@Transactional` на слушателе сделает запись в БД и offset атомарными: не сделает, БД просто коммитится первой.
- Вызов внешних HTTP-сервисов внутри транзакции: откат запустит их снова, поэтому им тоже нужны ключи идемпотентности.

### Kafka Streams
- Изменение топологии (новый `groupBy`, переименование хранилища) между деплоями может сделать старые changelog/repartition-топики несовместимыми; называй хранилища и процессоры явно и планируй сброс через `kafka-streams-application-reset`.
- `cleanUp()` при каждом старте выбрасывает локальное состояние и заставляет восстанавливать всё из changelog'ов: медленный старт на больших хранилищах.
- Один `application.id` у двух разных приложений делает их одной группой, и они отнимают друг у друга партиции.
- Join'ам нужны ко-партиционированные входы (одинаковое число партиций и ключ); иначе Streams делает repartition или падает.

### Тестирование со spring-kafka-test
- Один group id в разных тестовых классах на общем брокере: закоммиченные offset'ы из предыдущего класса заставляют consumer пропустить твою запись.
- `getSingleRecord` падает, если предыдущий тест оставил в топике лишние записи; изолируй топики или вычитывай их заранее.
- Фиксированные `ports` конфликтуют при параллельных форках тестов; оставляй случайные, если к брокеру не должен подключаться кто-то вне JVM.
- Встроенный брокер — не продовый: tiered storage, ACL или другая версия Kafka не проверяются; держи несколько тестов на Testcontainers.

### Свойства Boot, безопасность и наблюдаемость
- Свойство producer'а, положенное в `spring.kafka.consumer.properties`, молча игнорируется: ни ошибки, ни эффекта.
- `auto-offset-reset: latest` (значение Kafka по умолчанию) у новой группы пропускает всё, что опубликовано до первого старта.
- Observation на template, но не на слушателе (или наоборот), рвёт trace посередине.
- Пароли SASL прямо в `sasl.jaas.config` в Git; всегда используй плейсхолдеры.

- Связанное: [[kafka-producer]], [[kafka-consumer]], [[distributed-tracing]], [[esim-provisioning-platform]], [[circuit-breaker]], [[kafka-architecture]], [[message-queues-and-streams]], [[junit-and-mockito]], [[observability-three-pillars]], [[spring-boot-properties-and-profiles]]
