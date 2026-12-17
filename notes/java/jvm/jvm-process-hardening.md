---
title: Protecting a running JVM process
tags: [java, jvm, security, hardening, secrets]
learned: 2026-12-17
---
## TL;DR
JVM security has two different threat models. The verifier, class loaders and module encapsulation protect the process from **untrusted code or data coming in**. They do nothing against someone who **already has OS access to the host**: that person can attach to the JVM, dump the heap or read `/proc`, and every secret the app holds is theirs. Against that attacker the defence is the OS and the infrastructure: a dedicated user, no debugger attach, dumps nobody else can read, and secrets that are short-lived so a stolen copy is worth little. You cannot make theft impossible; you make it **limited (blast radius), short (TTL) and visible (audit)**.

## Key points
### Two threat models
| Attacker | Example | What protects you |
|---|---|---|
| Untrusted code or data enters the process | hand-crafted `.class` file, malicious serialized object, plugin JAR | bytecode verifier, class loaders ([[class-loading]]), JPMS encapsulation, deserialization filters ([[owasp-top-10-for-backend]]) |
| Already on the host | stolen SSH key, RCE in another container on the same Docker host, a shared CI runner | OS users, ptrace limits, container isolation, short-lived secrets ([[secrets-management]]) |

- There is no in-process sandbox any more: the Security Manager was deprecated in Java 17 (JEP 411) and permanently disabled in Java 24 (JEP 486). Isolate untrusted code in a separate process or container.

### What a heap dump or process memory contains
- **Every resolved property** in Spring's `Environment`: DB password, Keycloak client secret, Kafka credentials, as plain `String`s for the whole lifetime of the app.
- **Tokens**: JWTs and refresh tokens of in-flight requests, sessions, caches.
- **Personal data** being processed (passport fields, photos as `byte[]`), plus objects that are unreachable but not yet collected ([[garbage-collection]]).
- **Keys**: `PrivateKey`/`SecretKey` objects loaded from a `KeyStore`, TLS session keys inside `SSLContext`.
- Outside the heap ([[jvm-memory-areas]]): NIO/Netty direct buffers holding raw HTTP bodies, and loaded bytecode that reveals the business logic.

### What each kind of access gives
| Attacker's OS user | Can get |
|---|---|
| Different unprivileged user | the full command line via `ps` / `/proc/<pid>/cmdline` (all `-D` flags), dump and log files if they are world-readable. Not the process memory |
| Same user as the JVM | + `jcmd <pid> GC.heap_dump`, `jmap`, `/proc/<pid>/environ`, `/proc/<pid>/mem` via ptrace (if `ptrace_scope` allows) |
| root (or anyone in the `docker` group) | everything, including `docker inspect` env vars. Only secrets that never enter the process (HSM, KMS) stay safe |

### Leaks that need no memory access
- `-Dspring.datasource.password=...` on the command line: visible to **every** user on the box.
- `-XX:+HeapDumpOnOutOfMemoryError` writes the whole heap to `HeapDumpPath`; a readable directory hands out secrets without any attack.
- `/actuator/heapdump` exposed: the heap dump over HTTP. `/actuator/env` masks values by default since Spring Boot 3.0 (`show-values: never`), the heap dump has no masking.
- Heap dumps copied to a laptop or attached to a ticket "for analysis" carry production PII and credentials with them.

### Hardening checklist
- **Never run the application as root.** One dedicated non-root OS user per service, used by nothing else. In Docker: `USER app` in the Dockerfile ([[dockerfile-and-images]]); in Kubernetes: `runAsNonRoot: true`, `allowPrivilegeEscalation: false`. A root process that gets an RCE gives the attacker the whole host, not one service.
- **Isolate each service**: its own container, a read-only root filesystem, `--cap-drop ALL`, no `--privileged`, no mounted Docker socket, and a network where it can reach only what it needs ([[docker-containers-and-resources]], [[virtualization-and-containers]]). One compromised service must not see another service's files, memory or database.
- `kernel.yama.ptrace_scope = 2` (only admins may attach) or `3` (no attach at all) on the host.
- `-XX:+DisableAttachMechanism`: `jcmd`, `jmap` and `jstack` can no longer attach. Plan diagnostics in advance: start JFR at launch and keep the OOM dump path.
- `HeapDumpPath` in a `0700` directory owned by the app user; treat dumps as secrets, ship them to restricted storage and delete them.
- Management endpoints on a separate port, exposing only `health` and `prometheus` ([[api-security-checklist]]).
- Secrets as mounted files or from Vault, short-lived, never as `-D` flags ([[secrets-management]], [[workload-identity-and-secret-zero]]).
- Keys that must never leak live in an HSM or KMS and are used through `sign()`/`encrypt()` calls: the key never enters host memory, the same model payment HSMs use for card keys.

### `char[]` instead of `String`
- A `String` is immutable: no API can overwrite it, and it stays in the heap until the GC reuses that memory, which may be seconds or hours later. A `char[]` can be zeroed with `Arrays.fill(pwd, '\0')` right after use ([[strings-and-string-pool]]).
- In a Spring service it buys little: HikariCP and JDBC take the password as a `String`, HTTP headers and JWTs arrive as `String`s, and the GC may copy arrays while compacting. Short credential lifetimes protect far more than wiping buffers.

## Example
```bash
# 1. Why -D is a leak: run as ANY user on the host
$ ps -eo user,args | grep java
kyc   java -Dspring.datasource.password=S3cret -jar kyc-service.jar

# 2. Host setting: only root may attach to another process
echo 'kernel.yama.ptrace_scope = 2' | sudo tee /etc/sysctl.d/10-ptrace.conf
sudo sysctl --system

# 3. A hardened launch: dedicated user, private dump dir, no secrets on the command line
sudo install -d -o kyc -g kyc -m 0700 /var/lib/kyc/dumps /var/lib/kyc/jfr
sudo -u kyc java \
  -XX:+DisableAttachMechanism \
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/var/lib/kyc/dumps \
  -XX:StartFlightRecording=filename=/var/lib/kyc/jfr/app.jfr,maxsize=200m \
  -Dspring.config.import=optional:configtree:/run/secrets/ \
  -jar kyc-service.jar
# configtree:/run/secrets/ is only a path; the password is in the file /run/secrets/db-password (0400)
```

## Pitfalls
- "Only our team has SSH": shared jump hosts, CI runners and other containers on the same Docker host all count, and access to the Docker socket is root.
- Turning on `DisableAttachMechanism` without a plan, then having no way to take a thread dump during an incident.
- Believing `char[]` makes a Spring app's secrets safe; it is a small mitigation, not a control.
- Exposing `/actuator/heapdump` "only inside the network": anything that can reach it gets every secret and every customer record in memory.
- Expecting the Security Manager to sandbox plugins; it is gone since Java 24.
- Related: [[secrets-management]] for delivery of secrets, [[workload-identity-and-secret-zero]] for bootstrapping access to Vault.
