# Changelog

What was added or changed in the vault, newest first. One line per change, with the pull request in brackets.

## 2026-12-28
- **New note: Linux networking guide** (EN + RU, `devops/linux`): hands-on companion to the Linux networking stack note — path of a packet, TCP/IP layers, 15 interface types with commands, routing, ARP, DNS, ports, firewall and NAT, permanent configuration, troubleshooting, and 3 labs with network namespaces (cable, router, bridge); reuses the router animation. [#46](https://github.com/sarinzhan/dev-notes/pull/46)
- **Network routing animation:** one packet through a router in 10 steps (route lookup, ARP on both links, TTL, a new frame with new MACs and the same IPs), in Network routing (EN + RU). [#45](https://github.com/sarinzhan/dev-notes/pull/45)

## 2026-12-18
- **New note: Spring Security with Keycloak** (EN + RU, `spring/security`): Spring Security 7.2 + Keycloak 26.8 from the Spring side — resource server with a Keycloak role converter and `aud` check, method security, `oauth2Login()` / BFF with RP-initiated and back-channel logout, PKCE, client credentials with `RestClient`, token relay vs token exchange, `spring-security-test` and Testcontainers, Boot properties, production checklist, troubleshooting; 1 animation of all the flows. Keycloak server administration: more `keycloak-admin-client` gotchas (client UUID lookup, temporary passwords, RESTEasy clashes, SCIM). [#44](https://github.com/sarinzhan/dev-notes/pull/44)

## 2026-12-17
- **Keycloak + OAuth/OIDC: 2 new notes** (EN + RU). **Keycloak server administration for Java developers** (`spring/security`, Keycloak 26.8: realms, roles, groups, organizations, clients and mappers, auth flows and step-up, tokens and sessions, brokering and LDAP, `keycloak-admin-client`, Authorization Services, admin setting → Java code lookup) and **OAuth 2.0 and OpenID Connect primer** (`networking/security`: roles, auth code + PKCE in 11 steps, grants, JWT and claims, scopes, discovery, logout, glossary). The OAuth part of Authentication vs authorization is now a short pointer to the primer. [#43](https://github.com/sarinzhan/dev-notes/pull/43)
- **Spring for Apache Kafka: send/receive diagram** at the top of the note (template → producer factory → cluster → consumer factory → listener container → `@KafkaListener`). [#42](https://github.com/sarinzhan/dev-notes/pull/42)
- **Spring for Apache Kafka: one full reference note** (EN + RU), `spring/kafka/spring-kafka`: 4.2.x versions and 4.x changes, topics, `KafkaTemplate` (routing, request/reply), `@KafkaListener` and containers, ack modes, seeking, share consumers, JSON with Jackson 3, `DefaultErrorHandler`, DLT and `@RetryableTopic`, transactions, Kafka Streams, spring-kafka-test, Boot properties, security, observability. The old Spring Kafka consumer note is merged into it. STYLE.md: dropped the 300–900 words limit, long topics stay in one note. [#41](https://github.com/sarinzhan/dev-notes/pull/41)
- **JVM security: 2 new notes** (EN + RU): **Protecting a running JVM process** (`java/jvm`: two threat models, what a heap dump leaks, attach/ptrace, `-D` in `ps`, hardening checklist, `char[]` vs `String`) and **Workload identity and the secret zero problem** (`security-basics`: K8s service account JWT → Vault, claims, stolen-token blast radius, AppRole, dynamic DB credentials). Secrets management links to both. [#40](https://github.com/sarinzhan/dev-notes/pull/40)

## 2026-11-25
- **New note: Class loading, class loaders and parent delegation** (EN + RU, `java/jvm`): the 3 stages, Metaspace vs the `Class` object, when a class is loaded vs initialized, the loader table, parent delegation and where it is broken, a runnable demo with real output. Loading content moved here from Class initialization order, which now covers only the static/instance order. [#39](https://github.com/sarinzhan/dev-notes/pull/39)

## 2026-11-23
- **Concurrent collections** (EN + RU): the Thread-safe collections note reworked (which-to-use table, weakly consistent iterators, skip lists, copy-on-write snapshots); 2 new notes: **ConcurrentHashMap internals** (lock-free get, CAS/lock per bucket, CounterCells, cooperative resize, tree bins, bulk ops) and **Blocking queues** (4 method forms, 7 implementations compared, thread pool queues, backpressure, poison pill); a thread-safe counterparts table in the Collections map; 1 animation. [#38](https://github.com/sarinzhan/dev-notes/pull/38)
- **Java Collections Framework map:** the five red-black tree rules (behind `TreeMap`/`TreeSet`), EN + RU. [#37](https://github.com/sarinzhan/dev-notes/pull/37)

## 2026-10-30
- **"The problem it solves" block in all architecture notes** (32 notes, EN + RU): what goes wrong without the pattern, what it changes, when you don't need it. Shown as a highlighted box right after the TL;DR; scattered "why" text moved into it. [#35](https://github.com/sarinzhan/dev-notes/pull/35)
- **DDD animation:** one command end to end (bounded contexts, use case, aggregate and invariant, domain event, outbox, integration event, anti-corruption layer), in DDD basics. [#34](https://github.com/sarinzhan/dev-notes/pull/34)
- **Databases: notes from the Database Engineering course (sections 2–17).** New subsection `databases/internals` with 7 notes (storage pages and heap, row vs column, primary vs secondary indexes, B-tree vs B+tree, WAL/redo/undo, database engines, wire protocols); 7 more new notes (concurrency control, OFFSET vs keyset, cursors, Postgres architecture, Memcached, DB security, homomorphic encryption); 23 existing notes expanded (ACID, isolation levels rewritten, indexes, EXPLAIN, partitioning, sharding, replication, MongoDB/Redis internals…); B-tree content moved from trees-and-bst; 8 animations. [#33](https://github.com/sarinzhan/dev-notes/pull/33)

## 2026-10-29
- **Changes page on the site:** a "Changes" tab next to Notes and Graph shows this changelog (`#changes`). [#32](https://github.com/sarinzhan/dev-notes/pull/32)
- **Changelog added** (`CHANGELOG.md`), backfilled from all earlier PRs. [#31](https://github.com/sarinzhan/dev-notes/pull/31)
- **Networking restructured by layer** (fundamentals, ip-layer, transport, performance, protocols, security, tools). 18 new notes from course sections 2–8 (ARP, routing, TCP internals, UDP, TLS key exchange, tcpdump, Docker networking…); 10 animations. [#30](https://github.com/sarinzhan/dev-notes/pull/30)
- **New note: Compilers and linkers.** Toolchain stages, object files, linking, PLT/GOT, ELF/PE/Mach-O, runtimes, JIT and GC; 2 animations. Linking content moved here from the Process note. [#29](https://github.com/sarinzhan/dev-notes/pull/29)
- **New note: Virtualization and containers.** Hypervisors, namespaces, cgroups, OverlayFS; 2 animations. Container content moved here from the Docker and Linux kernel notes. [#28](https://github.com/sarinzhan/dev-notes/pull/28)
- **Socket management** completed (lecture parts 3–5): zero-copy, Nagle, C web server demo; 1 animation. [#27](https://github.com/sarinzhan/dev-notes/pull/27)
- **Storage management:** page cache write-back, the fsync story, database sync settings; 1 animation. [#26](https://github.com/sarinzhan/dev-notes/pull/26)
- **Process management:** fork and copy-on-write demo, the Postgres process model, mutex ownership; 1 animation. [#25](https://github.com/sarinzhan/dev-notes/pull/25)
- **CPU:** ALU adders, memchr, cache coherence, HTTP pipelining, reading `top`; 2 animations. [#24](https://github.com/sarinzhan/dev-notes/pull/24)
- **Memory management:** DRAM internals, DDR4 vs DDR5, one malloc vs a million; 2 animations. [#23](https://github.com/sarinzhan/dev-notes/pull/23)
- **Process:** linking, `/proc/<pid>/maps`, function calls, malloc; the stack-vs-heap note merged in; 2 animations. [#22](https://github.com/sarinzhan/dev-notes/pull/22)
- **System overview** expanded from the lecture, plus the HTTP request journey animation. [#21](https://github.com/sarinzhan/dev-notes/pull/21)
- **OS introduction** expanded with the "Why do we need an OS" and "OS functions" lectures. [#20](https://github.com/sarinzhan/dev-notes/pull/20)

## 2026-10-28
- **New note: Kernel vs user mode**; 2 animations. [#19](https://github.com/sarinzhan/dev-notes/pull/19)
- **New note: Socket management** (lecture parts 1–2), IO models merged in. [#18](https://github.com/sarinzhan/dev-notes/pull/18)
- **New note: Storage management**; 5 animations. [#17](https://github.com/sarinzhan/dev-notes/pull/17)
- **New note: Process management**; processes-and-threads and cpu-scheduling merged in; 4 animations. [#16](https://github.com/sarinzhan/dev-notes/pull/16)
- **New note: CPU** (components, instruction lifecycle, pipelining, parallelism); 4 animations. [#15](https://github.com/sarinzhan/dev-notes/pull/15)
- **New note: Memory management (RAM)**; virtual memory content merged in; 5 animations. [#14](https://github.com/sarinzhan/dev-notes/pull/14)
- **Process note:** heap, memory leaks, stack vs heap performance; heap animation. [#13](https://github.com/sarinzhan/dev-notes/pull/13)
- **Process note:** animation of a whole program running (machine code, registers, RAM). [#12](https://github.com/sarinzhan/dev-notes/pull/12)
- **One Process note** combining program, process, CPU cycle and stack frames. [#11](https://github.com/sarinzhan/dev-notes/pull/11)
- **Note order** in the OS section: introduction first, system architecture second. [#10](https://github.com/sarinzhan/dev-notes/pull/10)
- **Site typography:** Inter + JetBrains Mono. [#9](https://github.com/sarinzhan/dev-notes/pull/9)
- **Animations** get a step progress bar and step explanations. [#8](https://github.com/sarinzhan/dev-notes/pull/8)
- **Interactive visuals** for the system architecture overview. [#7](https://github.com/sarinzhan/dev-notes/pull/7)

## 2026-10-27
- **System architecture overview** expanded. [#6](https://github.com/sarinzhan/dev-notes/pull/6)
- **First OS notes:** OS introduction, architecture, process anatomy, CPU. [#5](https://github.com/sarinzhan/dev-notes/pull/5)
- **EN/RU language switch** and Russian translations of all notes. [#4](https://github.com/sarinzhan/dev-notes/pull/4)
- **Vault plan completed:** 159 new notes across 11 sections. [#3](https://github.com/sarinzhan/dev-notes/pull/3)
- **Vault restructured** into 11 sections; PLAN.md added. [#2](https://github.com/sarinzhan/dev-notes/pull/2)
- **Interview-prep batch:** 7 thin notes expanded, 12 new notes. [#1](https://github.com/sarinzhan/dev-notes/pull/1)
- **Vault created** from the old notes and published on GitHub Pages.
