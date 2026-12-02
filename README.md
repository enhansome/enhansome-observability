# Awesome Observability with stars

Monitoring as defined by the Oxford dictionary is to "Observe and check the progress or quality of (something) over a period of time; keep under systematic review".

For systems monitoring that means being able to give an overview over the state of a system by exposing key metrics about the systems. The monitoring can be implemented in different ways:

* one can push metrics from a service,
* pull metrics from it or
* use a combined hybrid approach

Furthermore, the concept of **observability** can be seen a superset of monitoring where it is a part of giving visibility into the system. Providing the  ability to reason about the system health in a better way.

It can be said to  consist of three parts:

* The **event logs** (can be in different forms, plain text, structured or binary and is in general about having a log about what happened at a certain time),
* The **metrics** (measurement over time, for example number of failed requests) and
* The **tracing** (represent related and distributed events together as a request flows through a system)

> **Metrics**, **Logs** and **Traces**: The Golden Triangle of Observability in Monitoring

This repo is not only for monitoring. As said Adrian Cole's in the talk about "[Observability 3 Ways](https://www.youtube.com/watch?v=juP9VApKy_I)" we are going to focus on the three types of systems necessaries to understand how your applications behave: Logging, Metrics & Tracing.

## Contents

* [1. Best Practices](#1-best-practices)
* [2. General Tools](#2-general-tools)
* [3. Collect](#3-collect)
* [4. Load Generators and Synthetic Traffic](#4-load-generators-and-synthetic-traffic)
* [5. Transport](#5-transport)
* [6. Collector](#6-collector)
* [7. Storage](#7-storage)
* [8. Visualization](#8-visualization)
* [9. Processing and Analyze and Act](#9-processing-and-analyze-and-act)
* [10. LLM & AI Observability](#10-llm--ai-observability)
* [11. GPU Observability](#11-gpu-observability)
* [12. Application Performance Monitoring Solutions (APM)](#12-application-performance-monitoring-solutions-apm)
* [13. Service Mesh](#13-service-mesh)
* [14. Observability as a Service](#14-observability-as-a-service)
* [15. Examples and Sandboxes](#15-examples-and-sandboxes)
* [16. References](#16-references)
* [17. License](#17-license)
* [18. Contributing](#18-contributing)

## 1. Best Practices

* [Best practices for monitoring cloud applications](https://docs.microsoft.com/en-us/azure/architecture/best-practices/monitoring)
* [RMM Network Device Monitoring Acceptance Checklist](https://izikipizi.github.io/nizlo-msp-operations-resources/rmm-network-device-monitoring-acceptance-checklist.html) - Vendor-neutral checklist and CSV template for validating discovery, polling, data freshness, alert delivery, failure behavior, recovery, and operational ownership during a monitoring trial.
* [The Three Pillars of Observability](https://learning.oreilly.com/library/view/distributed-systems-observability/9781492033431/ch04.html)
* [AIOps Platforms and Tools Compared](https://aiagentsearch.ai/aiops-platforms-and-tools.html) - Comparison of eight AIOps platforms on self-hosting, OpenTelemetry support, approval before automated remediation, MCP support, and billing.

## 2. General Tools

Before to start with huge observability solution. If you just need to control some application aspects, visualize how is working your system, or just identify a problem, may be usefull start with one, or a collection application, that help you to get this information in a **easy** and **cheap** way.

Additional to this, start with tools to get information about your system to determine if it's working well, can help you to define the final stack if you want to install a corporative solution to any project. I know some stories abot people that install, configure and even evolution some monitoring tools as a corporative solution, an when the solution is in production, they realize that the tools don't cover all the necessaries to control their applications :-D

Following you can see an interesting post from Netflix writteb by [Brendan Gregg](http://www.brendangregg.com/) that show this very clear.

<https://netflixtechblog.com/linux-performance-analysis-in-60-000-milliseconds-accc10403c55>

In the article you can see how with a few tools and in a short time, you can get a lot of information about your system ;-)

```
 $ uptime
 $ dmesg | tail
 $ vmstat 1
 $ mpstat -P ALL 1
 $ pidstat 1
 $ iostat -xz 1
 $ free -m
 $ sar -n DEV 1
 $ sar -n TCP,ETCP 1
 $ top
```

There are many more commands and methodologies you can apply to drill deeper.

* [NextReset](https://nextreset.ai/) - Independent AI service status resource with official incident source links and Codex reset history.

## 3. Collect

Get any data – metrics, events, logs, traces – from everywhere – systems, sensors, queues, databases and networks.

### Metrics

* [cAdvisor](https://github.com/google/cadvisor) ⭐ 19,563 | 🐛 81 | 🌐 Go | 📅 2026-11-20 - Container Advisor that provides container users an understanding of the resource usage and performance characteristics of their running containers.
* [ctop](https://github.com/bcicen/ctop) ⭐ 17,861 | 🐛 122 | 🌐 Go | 📅 2024-07-08 - Top-like interface for container metrics.
* [Node-exporter](https://github.com/prometheus/node_exporter) ⭐ 14,003 | 🐛 348 | 🌐 Go | 📅 2026-12-01 - Prometheus stack, Exporter for machine metrics.
* [Kuberhealthy](https://github.com/kuberhealthy/kuberhealthy) ⭐ 2,279 | 🐛 14 | 🌐 Go | 📅 2026-11-26 - Kubernetes operator for synthetic monitoring and continuous process verification.
* [sls-dev-tools](https://github.com/Theodo-UK/sls-dev-tools) ⭐ 871 | 🐛 62 | 🌐 JavaScript | 📅 2023-04-25 - The Developer Tools for the Serverless World - think Chrome Dev Tools but for Serverless.
* [ingraind](https://github.com/foniod/foniod) ⚠️ Archived - Security monitoring agent built around RedBPF for complex containerized environments and endpoints.
* [SSL Certificate Monitor](https://github.com/brancogao/ssl-certificate-monitor) ⭐ 15 | 🐛 0 | 🌐 TypeScript | 📅 2026-02-18 - Open-source SSL/TLS certificate expiry monitoring tool with email alerts for observability of certificate health.
* [DNS Propagation Checker](https://github.com/brancogao/dns-propagation-checker) ⭐ 1 | 🐛 0 | 🌐 TypeScript | 📅 2026-02-18 - Open-source DNS propagation monitoring tool with global DNS server coverage for DNS observability.
* [Check Expiry](https://github.com/hal-boring-utils/check-expiry-action) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-11-08 - GitHub Action for TLS certificate and domain-registration expiry checks, with workflow summaries and configurable warning thresholds.
* [otel-budget-check](https://github.com/northstarappstudio-ops/otel-budget-check) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-08-23 - GitHub Action that runs your tests with a local OTLP receiver and fails PRs on telemetry cost/cardinality regressions before merge.
* [Opentelemetry](https://opentelemetry.io/) - Integrated set of APIs and libraries as well as a collection mechanism via an agent and collector.
* [top](https://www.booleanworld.com/guide-linux-top-command/) - Allows users to monitor processes and system resource usage on Linux. It is one of the most useful tools in a sysadmin's toolbox, and it comes pre-installed on every distribution.
* [htop](https://support.cloudways.com/system-monitoring-using-htop-command/) - Command line utility that allows you to interactively monitor your system's vital resources or server's processes in real time.
* [OpenCensus](https://opencensus.io/) - Set of libraries for various languages that allow you to collect application metrics and distributed traces, then transfer the data to a backend of your choice in real time.
* [Opentracing](https://opentracing.io/) - Vendor-neutral APIs and instrumentation for distributed tracing.
* [Openmetrics](https://openmetrics.io/) - An effort to create an open standard for transmitting metrics at scale, with support for both text representation and Protocol Buffers.
* [Micrometer](https://micrometer.io/) - Simple facade over the instrumentation clients for the most popular monitoring systems, allowing you to instrument your JVM-based application code without vendor lock-in. Think SLF4J, but for metrics.

<!--lint ignore double-link-->

* [Elastic Beats](https://github.com/elastic/beats) ⭐ 12,657 | 🐛 1,138 | 🌐 Go | 📅 2026-12-02 - Lightweight shippers for Elasticsearch & Logstash, Elastic stack.
* [Tcollector](https://github.com/OpenTSDB/tcollector) ⭐ 508 | 🐛 25 | 🌐 Python | 📅 2024-06-10 - Data collection framework for OpenTSDB.
* [Collectd](http://collectd.org/) - The system statistics collection daemon.
* [Performance Co-Pilot](https://pcp.io/) - System performance analysis toolkit.

<!--lint ignore double-link-->

* [Kube State Metrics](https://github.com/kubernetes/kube-state-metrics) ⭐ 6,248 | 🐛 106 | 🌐 Go | 📅 2026-12-02 - The kube-state-metrics is a simple service that listens to the Kubernetes API server and generates metrics about the state of the objects.

* [netwatch](https://github.com/matthart1983/netwatch) ⭐ 3,915 | 🐛 4 | 🌐 Rust | 📅 2026-12-02 - Network diagnostics TUI for operators: real-time per-process connection attribution via an eBPF kprobe (with `lsof`/`ss` fallback), libpcap-based deep packet inspection across 13 protocols (TLS, QUIC, HTTP, DNS, SSH, MQTT, SNMP, ...), full RFC 9001 QUIC Initial decryption with cross-packet ClientHello reassembly, JA4 fingerprinting, TCP retransmit and out-of-order analytics, and an optional Landlock sandbox. Rust, MIT, macOS and Linux.

* [Express State Metrics](https://github.com/RafalWilinski/express-status-monitor) ⭐ 3,609 | 🐛 68 | 🌐 JavaScript | 📅 2026-02-16 - Simple, self-hosted module based on Socket.io and Chart.js to report realtime server metrics for Express-based node servers.

* [MyPerf4J](https://github.com/LinShunKang/MyPerf4J) ⭐ 3,566 | 🐛 6 | 🌐 Java | 📅 2026-07-31 - High performance Java APM. Powered by ASM. Try it. Test it. If you feel its better, use it.

* [Netflix Vector](https://github.com/Netflix/vector) ⚠️ Archived - An on-host performance monitoring framework which exposes hand picked high resolution metrics to every engineer's browser.

* [SkyAPM-dotnet](https://github.com/SkyAPM/SkyAPM-dotnet) ⭐ 1,655 | 🐛 3 | 🌐 C# | 📅 2026-11-22 - Native support agent in C# and .NETStandard platform, with the helps from Apache SkyWalking committer team.

* [Kepler](https://github.com/sustainable-computing-io/kepler) ⭐ 1,609 | 🐛 76 | 🌐 Go | 📅 2026-12-02 - Prometheus exporter that reads hardware power sensors and attributes energy use to Kubernetes nodes, containers, pods, and VMs.

* [pktvisor](https://github.com/ns1labs/pktvisor) ⭐ 528 | 🐛 3 | 🌐 C++ | 📅 2026-12-02 - Observability agent for summarizing high volume, information dense data streams down to lightweight, immediately actionable observability data directly at the edge.

* [inspectIT Ocelot](https://github.com/inspectIT/inspectit-ocelot) ⭐ 221 | 🐛 80 | 🌐 Java | 📅 2026-02-11 - Java agent for collecting performance, tracing and business data.

* [ros2\_pulse](https://github.com/TanayK07/ros2_pulse) ⭐ 59 | 🐛 1 | 🌐 C++ | 📅 2026-12-02 - LD\_PRELOAD library that counts per-topic publish and callback rates inside ROS 2 processes, with a Prometheus and OTLP exporter, alert rules and a Grafana dashboard.

* [duplicacy-exporter](https://github.com/GeiserX/duplicacy-exporter) ⭐ 7 | 🐛 0 | 🌐 Python | 📅 2026-12-01 - Real-time Prometheus exporter for Duplicacy backups with live speed, progress, and completion metrics.

* [Kilobat CLI](https://github.com/seifip/kilobat-cli) ⭐ 7 | 🐛 0 | 🌐 Swift | 📅 2026-12-02 - GPL-3.0-only macOS command-line network monitoring and diagnostics with JSON output and a local MCP server.

* [Whilo Trace](https://github.com/Whilo-Labs/whilo-trace) ⭐ 3 | 🐛 0 | 🌐 Rust | 📅 2026-11-26 - Desktop app and CLI that watch the network path to several hosts at once: per-hop packet loss and latency over time, local SQLite history and a report for the ISP. Rust, MIT or Apache-2.0.

* [certfan](https://github.com/Blackman99/certfan) ⭐ 2 | 🐛 0 | 🌐 Python | 📅 2026-10-26 - Checks that every A/AAAA address (or listed backend) behind a TLS hostname serves the same valid, unexpired certificate; exit codes, JSON and Prometheus textfile output.

* [PHPRay](https://github.com/stephen1137/phpray) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-09-24 - Always-on request tracing for PHP: records every request with its SQL fingerprints, outbound HTTP calls, errors and N+1 patterns, without a privileged agent.

* [Kamon](https://kamon.io/) - Monitoring applications running on the JVM.

* [server-spy](https://lennart-rth.github.io/server-spy/) - A monitoring tool for multi-run experiments on shared servers. It tracks congestion (PSI, scheduler wait) and shows how much specific runs got slowed down by other users' jobs, helping researchers identify skewed experiment comparisons.

### Tracing

* [Sleuth](https://docs.spring.io/spring-cloud-sleuth/docs/current/reference/html/) - Spring Cloud Sleuth implements a distributed tracing solution for Spring Cloud, borrowing heavily from Dapper, Zipkin and HTrace.

<!--lint ignore double-link-->

* [OpenTelemetry eBPF Instrumentation](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation) ⭐ 648 | 🐛 327 | 🌐 C | 📅 2026-12-02 - Zero-code instrumentation that uses eBPF to produce OpenTelemetry trace spans and RED metrics for HTTP/S and gRPC services, without changing the application; the upstream project of Grafana Beyla.
* [inspectIT Ocelot](https://github.com/inspectIT/inspectit-ocelot) ⭐ 221 | 🐛 80 | 🌐 Java | 📅 2026-02-11 - Java agent for collecting performance, tracing and business data.

### Logging

<!--lint ignore double-link-->

* [Elastic Beats](https://github.com/elastic/beats) ⭐ 12,657 | 🐛 1,138 | 🌐 Go | 📅 2026-12-02 - Lightweight shippers for Elasticsearch & Logstash, Elastic stack.
* [Grafana Alloy](https://github.com/grafana/alloy) ⭐ 3,724 | 🐛 1,320 | 🌐 Go | 📅 2026-12-02 - Grafana's OpenTelemetry Collector distribution that unifies logs, metrics, and traces in a single agent; the supported successor to Promtail and Grafana Agent.
* [mTAIL](http://ophilipp.free.fr/op_tail.htm) - Windows program that extract internal monitoring data from application logs for collection in a timeseries database.

### Events & Problems

* [kubernetes-event-exporter](https://github.com/opsgenie/kubernetes-event-exporter) ⚠️ Archived - This tool allows exporting the often missed Kubernetes events to various outputs so that they can be used for observability or alerting purposes.
* [KubeEye](https://github.com/kubesphere/kubeeye) ⭐ 849 | 🐛 38 | 🌐 Go | 📅 2025-06-25 - Aims to find various problems on Kubernetes, such as application misconfiguration (using Polaris), cluster components unhealthy and node problems (using Node-Problem-Detector).
* [kspan](https://github.com/weaveworks-experiments/kspan) ⭐ 806 | 🐛 20 | 🌐 Go | 📅 2023-06-24 - Turning Kubernetes Events into spans.
* [CrashPilot](https://github.com/CrashPilotX/crashpilot-agent) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-12-02 - Open-source (MIT) Linux crash forensics agent that explains why a machine went down: OOM kills, kernel panics, NVIDIA Xid GPU faults, thermal shutdowns, PCIe and disk errors. `crashpilot classify` works offline on pasted logs, and a Kubernetes DaemonSet is included.
* [kausa](https://github.com/fedeam/kausa) ⭐ 0 | 🐛 7 | 🌐 Rust | 📅 2026-12-01 - Kubernetes controller that groups the Warning events and failing Pods of a workload into one incident and writes an LLM-generated explanation as an Event on the workload. Read-only, redacts what it sends and works with local models. Pre-alpha.

## 4. Load Generators and Synthetic Traffic

* [Locust](https://github.com/locustio/locust) ⭐ 28,326 | 🐛 21 | 🌐 Python | 📅 2026-12-02 - Easy-to-use, distributed, user load testing tool. It is intended for load-testing web sites (or other systems) and figuring out how many concurrent users a system can handle.
* [Vegeta](https://github.com/tsenart/vegeta) ⭐ 25,264 | 🐛 126 | 🌐 Go | 📅 2026-11-18 - HTTP load testing tool built out of a need to drill HTTP services with a constant request rate. It can be used both as a command line utility and a library.
* [GoReplay](https://github.com/buger/goreplay) ⭐ 19,337 | 🐛 341 | 🌐 Go | 📅 2026-01-27 - Open-source tool for capturing and replaying live HTTP traffic into a test environment in order to continuously test your system with real data.
* [ghz](https://github.com/bojand/ghz) ⭐ 3,361 | 🐛 101 | 🌐 Go | 📅 2026-12-01 - Simple gRPC benchmarking and load testing tool inspired by hey and grpcurl.
* [Yandex Tank](https://github.com/yandex/yandex-tank) ⭐ 2,597 | 🐛 98 | 🌐 Python | 📅 2026-10-27 - Yandex.Tank is an extensible open source load testing tool for advanced Linux users which is especially good as a part of an automated load testing suite.
* [Taurus](https://github.com/Blazemeter/taurus) ⭐ 2,118 | 🐛 45 | 🌐 Python | 📅 2026-11-26 - Relies on JMeter, Gatling, Locust.io, Grinder and Selenium WebDriver as its underlying tools. Free and open source under Apache 2.0 License.
* [Bender](https://github.com/pinterest/bender) ⭐ 664 | 🐛 6 | 🌐 Go | 📅 2024-04-19 - Makes it easy to build load testing applications for services using protocols like HTTP, Thrift, Protocol Buffers and many more. Bender provides a library of flexible, powerful primitives that can be combined (with plain Go code) to build load testers customized to any use case and that evolve with your service over time.
* [Pandora](https://github.com/yandex/pandora) ⭐ 458 | 🐛 30 | 🌐 Go | 📅 2026-10-04 - High-performance load generator in Go language. It has built-in HTTP(S) and HTTP/2 support and you can write your own load scenarios in Go, compiling them just before your test.
* [phantom](https://github.com/yandex-load/phantom/tree/master/examples) ⭐ 72 | 🐛 4 | 🌐 C | 📅 2020-02-04 - Evgeniy Mamchits' phantom is a very fast (100 000+ RPS) shooter written in C++ (default).
* [Eventum](https://github.com/eventum-generator/eventum) ⭐ 71 | 🐛 11 | 🌐 Python | 📅 2026-10-20 - Data generation platform for producing synthetic event streams based on templates, scripts or log samples.
* [BFG](https://github.com/yandex-load/bfg) ⭐ 23 | 🐛 0 | 🌐 Python | 📅 2017-11-24 - A modular tool and framework for load generation that supports HTTP/2.
* [Trunks](https://github.com/straightdave/trunks) ⭐ 17 | 🐛 0 | 🌐 Go | 📅 2020-11-21 - Like every son, is derived from the father Vegeta with some enhanced skills.
* [drainwatch](https://github.com/jaynirmal15/drainwatch) ⭐ 0 | 🐛 1 | 🌐 Go | 📅 2026-10-01 - Generates TCP and UDP flows against a Kubernetes workload and measures what happens to them when the pod terminates, reporting connection fate, drain behavior, and endpoint-removal timing.
* [JMeter](https://jmeter.apache.org/) - Java application designed to load test functional behavior and measure performance. It was originally designed for testing Web Applications but has since expanded to other test functions.
* [K6](https://k6.io/) - Developer-centric, free and open-source load testing tool built for making performance testing a productive and enjoyable experience.
* [Gatling](https://gatling.io/) - Load test as code.
* [Keploy](https://keploy.io) - Captures real API traffic and replays it as regression tests with dependency mocks in isolated sandboxes. Free and open source under Apache 2.0 License.

## 5. Transport

The transport tools simply serve as transport pipelines for data. This includes messaging systems, proprietary protocols and exchange formats.

* [RocketMQ](https://github.com/apache/incubator-rocketmq) ⭐ 22,670 | 🐛 736 | 🌐 Java | 📅 2026-12-01 - A low latency, reliable, scalable, easy to use message oriented middleware born from alibaba massive messaging business.
* [Aeron](https://github.com/real-logic/Aeron) ⭐ 8,989 | 🐛 20 | 🌐 Java | 📅 2026-12-02 - Efficient reliable UDP unicast, UDP multicast, and IPC message transport.
* [Disque](https://github.com/antirez/disque) ⭐ 8,074 | 🐛 59 | 🌐 C | 📅 2021-03-17 - Distributed message broker.
* [VerneMQ](https://github.com/vernemq/vernemq) ⭐ 3,664 | 🐛 188 | 🌐 Erlang | 📅 2026-12-02 - Open source software, extendable, and enterprise support is available.
* [Mist](https://github.com/nanopack/mist) ⭐ 662 | 🐛 6 | 🌐 Go | 📅 2023-09-27 - A distributed, tag-based pub/sub service.
* [Ascoltatori](https://github.com/mcollina/ascoltatori) ⚠️ Archived - Pub/sub library for Node.
* [Malamute](https://github.com/zeromq/malamute) ⭐ 337 | 🐛 29 | 🌐 C | 📅 2025-06-25 - ZeroMQ enterprise messaging broker.
* [Stanza](https://github.com/observIQ/stanza) ⭐ 189 | 🐛 39 | 🌐 Go | 📅 2025-11-20 - Fast and lightweight log transport and processing agent. It's designed as a modern replacement for Fluentd, Fluent Bit, and Logstash.
* [Apache Kafka](http://kafka.apache.org/) - Publish-subscribe messaging rethought as a distributed commit log.
* [Vector](https://vector.dev/) - Collect, transform, and route all your logs and metrics with one simple tool.
* [Redis](https://redis.io/) - Open source, in-memory data structure store, used as a database, cache and message broker. It supports many different data structures such as stringes, hashes, list, etc.
* [Rsyslog](https://www.rsyslog.com/) - The rocket-fast system for log processing.
* [ØMQ](http://zeromq.org/) - Brokerless intelligent transport layer.
* [ActiveMQ](http://activemq.apache.org/) - Powerful open source messaging and integration patterns server.
* [Apollo](http://activemq.apache.org/apollo/) - Faster, more reliable, easier to maintain messaging broker built from the foundations of the original ActiveMQ.
* [Beanstalk](http://kr.github.io/beanstalkd/) - Simple, fast work queue.
* [Eventuate](http://eventuate.io/) - A platform for developing asynchronous microservices solving the distributed data management problems.
* [Mosca](http://www.mosca.io/) - MQTT broker as a module.
* [Mosquitto](http://mosquitto.org/) - Open source message broker that implements the MQTT protocol.
* [Nanomsg](http://nanomsg.org/) - Socket library that provides several common communication patterns for building distributed systems.
* [NATS](https://nats.io/) - Open source, high-performance, lightweight cloud messaging system.
* [NSQ](http://nsq.io/) - A realtime distributed messaging platform.
* [Pulsar](https://pulsar.apache.org/) - Distributed pub-sub messaging system.
* [Qpid](https://qpid.apache.org/) - Cross-platform messaging components built on AMQP.
* [RabbitMQ](https://www.rabbitmq.com/) - Open source Erlang-based message broker that just works.
* [Zenoh](https://zenoh.io/) - A low overhead, low latency, high throughput open-source protocol that blends traditional pub/sub with geo distributed storage, queries and computations for unifying data in motion, data at rest and computations.
* [Edge Stream Hub](https://hyperi.io/edge-stream-hub/) - Collects, filters and secures data at the source. Sends the filtered data to DFE, a SIEM or S3.

## 6. Collector

Receive data from the agents or instrumentation frameworks. The received data is usually persisted to some kind of storage or piped to another tool.

Depending on the collector type, performance data enhancement and modification is also possible inside of the collector.

In addition, collectors can have other responsibilities. For example, some expose the data access API, configuration points for the agents or user interface for interaction with the stored data.

### Metrics

* [Telegraf](https://github.com/influxdata/telegraf) ⭐ 17,932 | 🐛 431 | 🌐 Go | 📅 2026-12-02 - TICK stack, The plugin-driven server agent for collecting & reporting metrics.

<!--lint ignore double-link-->

* [statsd](https://github.com/statsd/statsd) ⭐ 18,078 | 🐛 94 | 🌐 JavaScript | 📅 2025-05-20 - A network daemon that runs on the Node.js platform and listens for statistics, like counters and timers, sent over UDP or TCP and sends aggregates to one or more pluggable backend services.
* [Prometheus](https://prometheus.io/) - The Prometheus monitoring system and time series database.
* [Grafana Mimir](https://grafana.com/oss/mimir/) - Mimir is an open source, horizontally scalable, highly available, multi-tenant TSDB for long-term storage for Prometheus.

### Logging

<!--lint ignore double-link-->

* [Loki](https://github.com/grafana/loki) ⭐ 29,324 | 🐛 1,056 | 🌐 Go | 📅 2026-12-02 - Horizontally-scalable, highly-available, multi-tenant log aggregation system inspired by Prometheus.
* [logdy](https://github.com/logdyhq/logdy-core) ⭐ 2,322 | 🐛 37 | 🌐 Go | 📅 2025-08-25 - Supercharge terminal logs with web browser UI and low-code. It's like jq, tail, less, grep and awk merged together and available in a clean UI. Self-hosted, single binary.
* [Logbook](https://github.com/zalando/logbook) ⭐ 2,069 | 🐛 30 | 🌐 Java | 📅 2026-11-16 - Extensible Java library to enable complete request and response logging for different client- and server-side technologies.
* [Brubeck](https://github.com/github/brubeck) ⚠️ Archived - Statsd-compatible stats aggregator written in C.
* [kibbr](https://github.com/pratyaydeep/kibbr) ⭐ 22 | 🐛 0 | 🌐 Rust | 📅 2026-11-17 - Log store for structured JSON logs that compresses them, often below zstd -19, and keeps them queryable from a CLI or web console. Single static Rust binary.
* [PFC-JSONL](https://github.com/ImpossibleForge/pfc-jsonl) ⭐ 7 | 🐛 0 | 📅 2026-06-19 - Specialized JSONL log compressor with block-level timestamp indexing for efficient log storage. \~9% compression ratio with Fluent Bit integration and DuckDB queryable archives.
* [logden](https://github.com/ginkida/logden) ⭐ 5 | 🐛 8 | 🌐 Go | 📅 2026-10-29 - Compact centralized logging gateway that ingests logs over HTTP into a Go stdlib service and stores them in ClickHouse, built to run on a \~1 GB RAM VPS.
* [Graylog](https://www.graylog.org/) - Simply great centralized log management.
* [GoAccess](https://goaccess.io/) - Open source real-time web log analyzer and interactive viewer that runs in a terminal in \*nix systems or through your browser. It provides fast and valuable HTTP statistics for system administrators that require a visual server report on the fly.
* [Last9](https://last9.io/docs/logs/) - Unified Logs Explorer with search, filters, SQL query support, and OpenTelemetry-native ingestion.

### Events

* Nothing for the moment :-P

### Configuration & Linters

* [Augur](https://github.com/starkross/augur) ⭐ 64 | 🐛 5 | 🌐 Open Policy Agent | 📅 2026-11-30 - Static analysis linter for OpenTelemetry Collector configurations. Detects misconfigurations, hardcoded credentials, and missing critical components (memory limiters, batch processors) before deployment. Built on OPA/Rego with customizable policies and CI/CD integration.
* [zeroreads](https://github.com/Bisman-Singh/zeroreads) ⭐ 10 | 🐛 9 | 🌐 Go | 📅 2026-11-29 - Finds the Loki log lines no logged query, alert or dashboard reads, proves it for each rule, and writes OpenTelemetry Collector, Vector or Fluent Bit configuration that aggregates, samples, archives or drops them, with a shadow mode that measures before anything is removed.
* [amlint](https://github.com/danikdanik2013/amlint) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2026-10-21 - Linter and routing simulator for Prometheus Alertmanager configurations. Finds routes that never match, inhibit rules that mute too much and notification templates that fail at send time, and runs routing unit tests in CI.
* [OpenTelemetry Collector Recipes](https://github.com/Fractal-Techware/opentelemetry-collector-recipes) ⭐ 0 | 🐛 0 | 🌐 Shell | 📅 2026-10-09 - OpenTelemetry Collector configurations validated in CI against a pinned otelcol-contrib version, covering a hardened OTLP agent, file logs to Loki via OTLP and basic PII redaction with OTTL.

## 7. Storage

### Time Series Database

<!--lint ignore double-link-->

* [GreptimeDB](https://github.com/GreptimeTeam/greptimedb) ⭐ 6,857 | 🐛 409 | 🌐 Rust | 📅 2026-12-02 - Open-source, cloud-native observability database with unified SQL and PromQL support for metrics, logs, and traces.
* [Netflix Atlas](https://github.com/Netflix/atlas) ⭐ 3,589 | 🐛 13 | 🌐 Scala | 📅 2026-12-01 - Atlas features in-memory data storage, allowing it to gather and report very large numbers of metrics, very quickly.
* [Metric Tank](https://github.com/grafana/metrictank) ⚠️ Archived - Provides high availability and efficient long-term storage, retrieval, and processing for large-scale environments.
* [LynxDB](https://github.com/lynxbase/lynxdb) ⭐ 302 | 🐛 156 | 🌐 Go | 📅 2026-12-01 - Lightweight columnar log analytics database with a pipe-style query language inspired by SPL.
* [Prometheus](https://prometheus.io/) - The Prometheus monitoring system and time series database.
* [VictoriaMetrics](https://victoriametrics.com/) - Fast, cost-effective and scalable monitoring solution and time series database.
* [InfluxDB](https://influxdata.com) - Open-source time series database developed by InfluxData.
* [OpenTSDB](http://opentsdb.net/) - Distributed, scalable time series database, written in Java.
* [kairosDB](http://kairosdb.github.io/) - Fast Time Series Database on Cassandra.
* [Graphite](https://graphiteapp.org/) - Store numeric time-series data and render graphs of this data on demand.
* [M3DB](https://www.m3db.io/) - Fully open source metrics platform built on M3DB, a distributed timeseries database.
* [TimescaleDB](https://www.timescale.com/) - PostgreSQL for time‑series.
* [QuestDB](https://questdb.com/) - The fastest open source time series database.

### Time Series Cache

* [Trickster](https://github.com/Comcast/trickster) ⭐ 2,093 | 🐛 16 | 🌐 Go | 📅 2026-11-17 - Open Source HTTP Reverse Proxy Cache and Time Series Dashboard Accelerator.

### "Meta Projects" (data storage, multi-tenant, aggregation, high availability, etc)

* [Cortex](https://github.com/cortexproject/cortex) ⭐ 5,884 | 🐛 288 | 🌐 Go | 📅 2026-12-02 - Horizontally scalable, highly available, multi-tenant, long term storage for Prometheus.
* [M3](https://github.com/m3db/m3) ⭐ 4,909 | 🐛 176 | 🌐 Go | 📅 2026-11-14 - Distributed TSDB and Query Engine, Prometheus Sidecar, Metrics Aggregator, and more such as Graphite storage and query engine.
* [Promscale](https://github.com/timescale/promscale) ⚠️ Archived - Unified metric and trace observability backend for Prometheus, Jaeger and OpenTelemetry built on PostgreSQL and TimescaleDB.
* [Observatorium](https://github.com/observatorium/observatorium) ⭐ 226 | 🐛 24 | 🌐 Go | 📅 2025-04-16 - This system will allow you to ingest, store and use common observability signals like metrics, logging and tracing.
* [PulsusDB](https://github.com/digitalis-io/pulsusdb) ⭐ 4 | 🐛 23 | 🌐 Rust | 📅 2026-12-02 - Open-source observability backend for metrics, logs and traces, using ClickHouse with OpenTelemetry ingestion and PromQL, LogQL and TraceQL query APIs.
* [qryn](https://qryn.metrico.in/) - Polyglot monitoring and observability.
* [Thanos](https://thanos.io/) - Highly available Prometheus setup with long term storage capabilities.
* [Opstrace](https://opstrace.com/) - The Opstrace Distribution is a secure, horizontally-scalable, open source observability platform that you can install in your cloud account.
* [Apache HBase](https://hbase.apache.org/) - The Hadoop database, a distributed, scalable, big data store.

### Tracing

<!--lint ignore double-link-->

* [Zipkin](https://github.com/openzipkin/zipkin) ⭐ 17,482 | 🐛 176 | 🌐 Java | 📅 2026-11-18 - A distributed tracing system.
* [Grafana Tempo](https://github.com/grafana/tempo) ⭐ 5,608 | 🐛 161 | 🌐 Go | 📅 2026-12-02 - Open source, easy-to-use and high-scale distributed tracing backend.
* [Jaeger](https://www.jaegertracing.io/) - Monitor and troubleshoot transactions in complex distributed systems.

<!--lint ignore double-link-->

* [Haystack](https://expediadotcom.github.io/haystack/) - A resilient, scalable tracing and analysis system.

### Search Engine

* [Apache Lucene](https://lucene.apache.org/) - Java library providing powerful indexing and search features.
* [Apache Solr](https://solr.apache.org/) - Solr is the popular, blazing-fast, open source enterprise search platform built on Apache Lucene.
* [Elasticsearch](https://www.elastic.co/es/enterprise-search) - Free and Open, Distributed, RESTful Search Engine.

### Graph Database

* [Neo4j](https://github.com/neo4j/neo4j) ⭐ 17,531 | 🐛 263 | 🌐 Java | 📅 2026-11-23 - Graphs for Everyone.
* [ArangoDB](https://www.arangodb.com/) - Natively store data for graph, document and search needs.

### SQL Database

* [PostgreSQL](https://github.com/postgres/postgres) ⭐ 23,047 | 🐛 0 | 🌐 C | 📅 2026-12-02 - Open source relational database.
* [MySQL](https://www.mysql.com/) - Relational database management system.
* [MariaDB](https://mariadb.org/) - Open source relational database.
* [CockroachDB](https://www.cockroachlabs.com/) - Delivers Distributed SQL, combining the familiarity of relational data with limitless, elastic cloud scale, bulletproof resilience, and more.
* [ClickHouse](https://clickhouse.com/) - Fast open-source OLAP database management system.

### NoSQL Database (The Others :-P)

* [Apache Cassandra](https://cassandra.apache.org/) - Scalability and high availability with linear scalability and proven fault-tolerance on commodity hardware or cloud infrastructure.
* [MongoDB](https://www.mongodb.com/) - Document database with the scalability and flexibility that you want with the querying and indexing that you need.
* [Redis](https://redislabs.com/) - Multi-model NoSQL database server enables search, messaging, streaming, graph, and other capabilities.
* [RethinkDB](https://rethinkdb.com/) - Pushes JSON to your apps in realtime.
* [SQLite](https://www.sqlite.org/index.html) - C-language library that implements a small, fast, self-contained, high-reliability, full-featured, SQL database engine.
* [CouchDB](https://couchdb.apache.org/) - Seamless multi-master sync, that scales from Big Data to Mobile, with an Intuitive HTTP/JSON API and designed for Reliability.

## 8. Visualization

### General & Tools

* [Flame Scope](https://github.com/Netflix/flamescope) ⭐ 3,121 | 🐛 41 | 🌐 Python | 📅 2023-10-06 - FlameScope is a visualization tool for exploring different time ranges as Flame Graphs.
* [ExplorViz](https://github.com/ExplorViz) - Live trace visualization for large software landscapes.
* [Flame Graph](https://www.brendangregg.com/flamegraphs.html) - Visualization of profiled software, allowing the most frequent code-paths to be identified quickly and accurately.

### Dashboarding

* [Kibana](https://github.com/elastic/kibana) ⭐ 21,405 | 🐛 14,632 | 🌐 TypeScript | 📅 2026-12-02 - Elastic stack.
* [Chronograf](https://github.com/influxdata/chronograf) ⭐ 1,568 | 🐛 53 | 🌐 TypeScript | 📅 2026-12-02 - User interface and administrative component of the InfluxDB platform.
* [Skooner](https://github.com/skooner-k8s/skooner) ⭐ 1,443 | 🐛 109 | 🌐 JavaScript | 📅 2024-06-30 - Simple Kubernetes real-time dashboard and management.
* [SLO-Tracker](https://github.com/roshan8/slo-tracker) ⭐ 400 | 🐛 2 | 🌐 TypeScript | 📅 2023-01-30 - A simple but effective way to track SLO's and Error budgets. SLO-tracker can be integrated with few alerting tools via webhook integration to receive SLO voilating incidents.
* [StatLite](https://github.com/PVRLabs/statlite) ⭐ 277 | 🐛 1 | 🌐 Go | 📅 2026-12-02 - Ultra-light self-hosted metrics dashboard for small Spring Boot deployments. Polls Spring Boot Actuator directly, stores samples in SQLite, and runs as a single Go binary.
* [KubeStellar Console](https://github.com/kubestellar/console) ⭐ 155 | 🐛 95 | 🌐 TypeScript | 📅 2026-12-02 - AI-powered multi-cluster Kubernetes dashboard with real-time observability across edge and cloud clusters, CNCF project integrations (Prometheus, Grafana, Istio, Falco, OPA), and 160+ monitoring cards.
* [Grafana](https://grafana.com/oss/grafana/) - The first really good dashboard for displaying metrics.

<!--lint ignore double-link-->

* [Grafterm](https://github.com/slok/grafterm) ⭐ 1,147 | 🐛 11 | 🌐 Go | 📅 2022-06-10 - Visualize metrics dashboards on the terminal, like a simplified and minimalist version of Grafana for terminal.
* [PromViz](https://github.com/nghialv/promviz) ⭐ 955 | 🐛 7 | 🌐 Go | 📅 2024-07-02 - Application that helps you visualize the traffic of your cluster from Prometheus data.
* [Oxynote](https://github.com/oxynote/oxynote) ⭐ 724 | 🐛 120 | 🌐 Go | 📅 2026-12-02 - Self-hosted documentation workspace where pages embed live Prometheus charts next to the text explaining them, with draft review for runbooks.
* [Grizzly](https://github.com/grafana/grizzly) ⚠️ Archived - A utility for managing various observability resources with Jsonnet.
* [PromPilot](https://github.com/ismailperim/prompilot) ⭐ 4 | 🐛 3 | 🌐 Python | 📅 2026-11-26 - Self-hosted assistant that turns natural-language requests into Prometheus dashboards and exports them as Grafana JSON.
* [RKE2 observability pack](https://github.com/lbarrosby/rke2-observability-pack) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-11-07 - Grafana dashboards and Prometheus alerts for RKE2 clusters: control plane, embedded etcd and its snapshots, certificates, networking, ingress, and cost per namespace with or without OpenCost.
* [Prometheus](https://prometheus.io/) - The Prometheus monitoring system and time series database.

### Tracing

<!--lint ignore double-link-->

* [Zipkin](https://github.com/openzipkin/zipkin) ⭐ 17,482 | 🐛 176 | 🌐 Java | 📅 2026-11-18 - A distributed tracing system.
* [Grafana Tempo](https://github.com/grafana/tempo) ⭐ 5,608 | 🐛 161 | 🌐 Go | 📅 2026-12-02 - Open source, easy-to-use and high-scale distributed tracing backend.
* [Jaeger](https://www.jaegertracing.io/) - Monitor and troubleshoot transactions in complex distributed systems.

<!--lint ignore double-link-->

* [Haystack](https://expediadotcom.github.io/haystack/) - A resilient, scalable tracing and analysis system.
* [Last9](https://last9.io/docs/traces/) - Traces Explorer with filtering, span attributes, waterfall visualizations, and SQL ad-hoc querying; fully OpenTelemetry-native.

### Graph of Nodes

* [Vizceral](https://github.com/netflix/vizceral) ⭐ 4,100 | 🐛 54 | 🌐 JavaScript | 📅 2023-11-28 - Component for displaying traffic data on a WebGL canvas. If a graph of nodes and edges with data about traffic volume is provided, it will render a traffic graph animating the connection volume between nodes.
* [Novatec Service Dependency Graph Panel](https://github.com/NovatecConsulting/novatec-service-dependency-graph-panel) ⭐ 214 | 🐛 52 | 🌐 TypeScript | 📅 2026-02-07 - A Grafana panel for visualizing a Service Dependency Graph.

### Uptime

* [Uptime Kuma](https://github.com/louislam/uptime-kuma) ⭐ 95,133 | 🐛 884 | 🌐 JavaScript | 📅 2026-12-02 - Self-hosted uptime monitoring for HTTP(s), TCP, ping, DNS, push heartbeats and Docker containers, with status pages and notifications to 90+ services.
* [BlueWave Uptime](https://github.com/bluewave-labs/bluewave-uptime) ⭐ 11,151 | 🐛 115 | 🌐 TypeScript | 📅 2026-12-02 - Open-source, self-hosted monitoring tool built with React.js, Node.js, and MongoDB, designed to track server uptime, response times, and incidents in real-time with beautiful visualizations.
* [SiteWatcher](https://github.com/NikKurkov/sitewatcher) ⭐ 4 | 🐛 1 | 🌐 Python | 📅 2026-11-27 - Self-hosted website uptime and response-time monitoring with TLS certificate expiry, domain registration expiry, and public status pages.
* [gha-deadman](https://github.com/GeiserX/gha-deadman) ⭐ 2 | 🐛 0 | 🌐 Shell | 📅 2026-12-01 - Dead-man's switch that runs on GitHub Actions, free on a public repository. Probes a URL on a schedule from outside your network and sends Telegram alerts when it goes down, reminders while it stays down, and one on recovery.
* [Some Systems Operational](https://github.com/thumsl/somesystemsoperational) ⭐ 1 | 🐛 0 | 🌐 JavaScript | 📅 2026-11-20 - Open source, self-hostable aggregator of the official status pages of 250+ cloud and SaaS providers, with 90-day incident history and a keyless JSON API.
* [API Status Check](https://apistatuscheck.com) - Free real-time status monitoring for 285 developer APIs across 29 categories, including AWS, Stripe, GitHub, and OpenAI. Track third-party API availability with alerts and status pages.
* [Monitive](http://monitive.com) - Free for 1 service, checked every 10 minutes with unlimited email & twitter alerts.
* [OutageDeck](https://outagedeck.com) - Third-party cloud and SaaS status monitoring with incident history, dependency stack checks, alerts, and a keyless JSON API.
* [UptimeRobot](https://uptimerobot.com) - Free for 50 monitors, checked every 5 minutes.
* [Uptimeify.io](https://uptimeify.io) - Website and API monitoring with global uptime checks, instant alerts, and hosted status pages.
* [OverOps](https://www.overops.com) - Provides Automated Root Cause (ARC) analysis to reduce the time to identify and fix critical production application errors.
* [Freshping](https://freshping.io) - Free for 50 monitors, checked every 1 minutes. Status pages, monitoring of HTTP (and DNS, ICMP, TCP/UDP), select region of monitoring.
* [FlareWarden](https://flarewarden.com) - Uptime, content, dependency, and SSL monitoring with multi-region verification and status pages. Free plan includes 15 monitors, 5-minute checks, and 90 days of history.
* [Oh Dear](https://ohdear.app) - Uptime, performance, SSL certificate, broken link, and DNS monitoring, with hosted status pages.
* [Drumbeats](https://drumbeats.io) - Cron, heartbeat, and HTTP uptime monitoring for background jobs and services, with duration/hang alerts, concurrent-job correlation, incident management, and hosted status pages. Free for up to 50 monitors, 200K Beats/mo, no credit card. One curl ping instruments a job; no agent or SDK.
* [Hyperping](https://hyperping.com) - Uptime, API, cron, and server monitoring from 18 locations, with on-call scheduling, escalation policies, and hosted status pages.
* [Prismix](https://prismix.dev) - Real-time status monitoring and incident tracking for 75+ AI services (OpenAI, Anthropic, Cursor, Gemini). Free REST API at /api/v1/statuses, email/webhook alerts, 30-day uptime history.
* [sunwatch](https://sunwatch.sunfamily.xyz) - Crypto-paid uptime monitoring for side projects. 3 free monitors; extras are $1/monitor/month via USDC on Base. Webhook alerts on down/up state changes. Open source.
* [Merlonix](https://merlonix.com) - Uptime, SSL certificate, and DNS monitoring with white-label hosted status pages and a built-in MCP server for AI-agent access. Free plan includes 3 monitors, no credit card.
* [LastPing](https://lastping.dev) - Dead man's switch monitoring for cron jobs, CI/CD pipelines and AI agents. A job checks in with one HTTP request after it runs; an incident opens when it goes silent, stalls or fails, with alerts to email, Slack, Discord, Telegram and webhooks. Free for individuals; includes an MCP server and a Terraform provider.
* [Vivere](https://vivere.dev) - Heartbeat monitoring for cron jobs, scheduled automations and AI agents, with HTTP uptime checks and status pages. Free for up to 25 monitors.
* [exit1.dev](https://exit1.dev) - Uptime monitoring for websites, APIs and servers with live probe timings, SSL and domain expiry alerts, and status pages. Free for 50 monitors, checked every 5 minutes.
* [Visual Sentinel](https://visualsentinel.com) - Uptime, SSL, DNS history, performance and pixel-level visual monitoring in a real headless browser, with status pages and 10 alert channels including WhatsApp Business. Paid plans from $15/month.
* [Fettle](https://fettle.sh) - HTTP, SSL, ping, TCP, DNS and cron heartbeat monitoring from multiple regions, with hosted status pages, a REST API on every plan and an MCP server. Free plan includes 20 monitors with 3-minute checks from a region of your choice.
* [maintenant](https://maintenant.dev/) - Self-hosted monitoring for Docker, Swarm and Kubernetes covering container discovery, endpoint and TLS checks, cron heartbeats, logs, image updates and a status page, in a single Go binary.
* [SolidPing](https://solidping.io) - Open-source, self-hostable uptime monitoring with 40 check types, multi-region workers, private agents, status pages, incidents and on-call escalation. Single Go binary (AGPL-3.0).
* [Pingstack](https://pingstack.io) - Heartbeat monitoring for cron jobs and scheduled tasks, plus website, TCP, DNS, SSL certificate and domain expiry checks from multiple regions, with hosted status pages, a REST API and an MCP server. Free plan includes 15 checks at 5-minute intervals and 1 status page.
* [WatchFor](https://watchfor.io/) - Uptime, API, SSL, DNS and cron heartbeat monitoring from 20 locations, Linux server monitoring through an open-source agent, on-call schedules and hosted status pages, with a REST API and an MCP server. Free plan includes 15 monitors.
* [12happy](https://www.12hpy.com/) - Hosted uptime monitoring and status pages. Free for 50 monitors, checked every 5 minutes; each failure is confirmed from a second location before alerting.

## 9. Processing and Analyze and Act

Tools for rocessing the system data.

* Pipeline tools that receive system data in one format, buffer or generate additional value on the raw data, and usually output or store it in another or the same format
* Usually ingests the data from a multitude of sources and also sends the results to different destinations
* Can setup alerts with a simple click or perform complex anomaly detection based on machine learning algorithms
* Send alerts to popular services like Slack, Email, SMS or PagerDuty
* Create custom triggers to perform any action. Integration with the corporative systems like Jira, CI/CD environment, source code anayze tools, etc.

### Processing

* [Vector](https://github.com/timberio/vector) ⭐ 23,046 | 🐛 2,607 | 🌐 Rust | 📅 2026-12-02 - High-performance observability data router. It makes collecting, transforming, and sending logs, metrics, and events easy. It decouples data collection & routing from your services, giving you control and data ownership, among many other benefits.
* [Logstash](https://www.elastic.co/es/products/logstash) - Open source, server-side data processing pipeline that ingests data from a multitude of sources simultaneously, transforms it, and then sends it to your favorite "stash".
* [Fluentd](https://www.fluentd.org/) - Open source data collector for unified logging layer.

<!--lint ignore double-link-->

* [secure-log2test](https://github.com/golikovichev/secure-log2test) ⭐ 3 | 🐛 0 | 🌐 Python | 📅 2026-11-30 - Python CLI that turns structured Kibana and Elasticsearch log exports into runnable pytest regression suites. Runs fully on-premises with no external API calls; auth headers and secret-looking body fields are redacted before output.
* [MB3R Stack](https://github.com/MB3R-Lab/mb3r-stack) ⭐ 1 | 🐛 5 | 🌐 Python | 📅 2026-10-29 - Model-based resilience toolchain combining telemetry-driven topology discovery with virtual failure simulation for continuous resilience assessment and pre-release analysis.
* [log10x-mcp](https://github.com/log-10x/log10x-mcp) ⭐ 1 | 🐛 6 | 🌐 TypeScript | 📅 2026-11-24 - MCP server that ranks log patterns by volume and cost and plans compact, tier down or offload for the excess over each cap on Splunk, Datadog, Elasticsearch, CloudWatch and ClickHouse. Runs locally; read-only without an API key.
* [LogReducer](https://github.com/hyperi-io/logreducer) ⭐ 0 | 🐛 3 | 🌐 Python | 📅 2026-12-02 - Reduces gigabytes of logs to a small sample. The sample keeps every log pattern and every error. CLI or Python library.
* [Haystack](https://expediadotcom.github.io/haystack/) - A resilient, scalable tracing and analysis system.
* [Kapacitor](https://www.influxdata.com/time-series-platform/kapacitor/) - Real-time streaming data processing engine.
* [Data Fusion Engine](https://hyperi.io/data-fusion-engine/) - Writes data from every source to ClickHouse with its context joined in. Has ready-to-use schemas, pipelines and dashboards. Runs in your environment.

### Alerts

* [Sloth](https://github.com/slok/sloth) ⭐ 2,582 | 🐛 22 | 🌐 Go | 📅 2026-10-28 - Easy and simple Prometheus SLO (service level objectives) generator.
* [Pyrra](https://github.com/pyrra-dev/pyrra) ⭐ 1,580 | 🐛 83 | 🌐 Go | 📅 2026-12-02 - Kubernetes operator and UI that turns SLO definitions into Prometheus recording rules and multi-window, multi-burn-rate alerts.
* [slo-burn-rate-alerts](https://github.com/oreondev/helm-charts/tree/main/charts/slo-burn-rate-alerts) ⭐ 0 | 🐛 5 | 🌐 Go Template | 📅 2026-11-05 - Helm chart that turns a list of SLOs into multi-window burn-rate alerts and recording rules for the Prometheus Operator.

<!--lint ignore double-link-->

* [ElastAlert](https://github.com/Yelp/elastalert) ⭐ 7,976 | 🐛 1,399 | 🌐 Python | 📅 2024-08-07 - Easy & Flexible Alerting With Elasticsearch.
* [Bosun](https://bosun.org/) - Is an open-source, MIT licensed, monitoring and alerting system.
* [Last9](https://last9.io/docs/alert-group/) - Alert Studio for managing alerts with flexible grouping, routing, and correlation, built on top of OpenTelemetry signals.

<!--lint ignore double-link-->

* [Prometheus Alertmanager](https://github.com/prometheus/alertmanager) ⭐ 8,718 | 🐛 462 | 🌐 Go | 📅 2026-12-01 - Prometheus stack, Prometheus Alertmanager, written in go.
* [Kapacitor](https://github.com/influxdata/kapacitor) ⭐ 2,379 | 🐛 832 | 🌐 Go | 📅 2026-12-02 - TICK stack, written in go.
* [Haystack](https://expediadotcom.github.io/haystack/) - A resilient, scalable tracing and analysis system.
* [X-Pack](https://www.elastic.co/cn/products/x-pack) - Elastic stack.

<!--lint ignore double-link-->

* [Nightingale](https://github.com/ccfos/nightingale) ⭐ 13,541 | 🐛 214 | 🌐 Go | 📅 2026-12-02 - Self-hosted alerting engine for metrics, logs, and databases, including Prometheus, VictoriaMetrics, Elasticsearch, and ClickHouse.

* [Seyren](https://github.com/scobal/seyren) ⭐ 860 | 🐛 59 | 🌐 Java | 📅 2022-12-16 - An alerting dashboard for Graphite.

* [NthLayer](https://github.com/rsionnach/nthlayer) ⭐ 17 | 🐛 32 | 🌐 Python | 📅 2026-12-02 - Reliability requirements as code. Generates Grafana dashboards, Prometheus alerts, SLOs, and PagerDuty configs from service.yaml. Includes deployment gates that block deploys when error budget is exhausted.

* [dead-mans-switch](https://github.com/jimy-r/dead-mans-switch) ⭐ 1 | 🐛 1 | 🌐 Python | 📅 2026-11-06 - Sentinel-freshness checker for scheduled jobs that alerts on missing success instead of on errors.

* [devalerts](https://github.com/sslinNn/devalerts) ⭐ 0 | 🐛 2 | 🌐 Python | 📅 2026-10-16 - Zero-dependency Python library that sends unhandled exceptions straight to Telegram or Slack, with fingerprint-based dedup and rate-limiting.

* [SLO Error Budget Calculator](https://github.com/kkkevins/slo-error-budget-calculator) ⭐ 0 | 🐛 0 | 🌐 HTML | 📅 2026-11-27 - Browser-based SLO error budget and burn-rate calculator that generates multiwindow, multi-burn-rate Prometheus alerting rules.

* [Bosun](https://bosun.org/) - Time Series Alerting Framework.

* [Moira](https://github.com/moira-alert) - Most powerful alerting system, backed by Graphite.

* [Alerta](https://alerta.io/) - Tool used to consolidate and de-duplicate alerts from multiple sources for quick "at-a-glance" visualisation.

* [Flapjack](http://flapjack.io/) - Monitoring notification routing & event processing system.

* [Cabot](https://cabotapp.com/) - Get alerted when services go down or metrics go crazy.

* [Awesome Prometheus Alerts](https://samber.github.io/awesome-prometheus-alerts/) - Collection of ready-to-use Prometheus alerting rules for databases, message brokers, Kubernetes, runtimes, and network devices.

* [RMM Alert Escalation Matrix](https://izikipizi.github.io/nizlo-msp-operations-resources/rmm-alert-escalation-matrix-template.html) - Editable alert-escalation matrix template for defining severity, ownership, response targets, notification channels, and escalation steps.

### Triggers

* [Odin](https://github.com/theycallmemac/odin) ⭐ 483 | 🐛 46 | 🌐 Go | 📅 2023-12-08 - A programmable, observable and distributed job orchestration system.
* [prometheus-am-executor](https://github.com/imgix/prometheus-am-executor) ⚠️ Archived - HTTP server that receives alerts from the Prometheus Alertmanager and executes a given command with alert details set as environment variables.
* [Akmatori](https://github.com/akmatori/akmatori) ⭐ 63 | 🐛 30 | 🌐 Go | 📅 2026-12-02 - Open source (Apache-2.0), self-hosted AIOps platform that receives alerts from Alertmanager, PagerDuty, Grafana, Datadog and Zabbix webhooks, runs an LLM agent investigation through tools such as SSH, Kubernetes and VictoriaMetrics, and puts risky remediation actions behind approval in the UI or Slack.

### Anomalies Detection

* [Chaos Genius](https://github.com/chaos-genius/chaos_genius) ⚠️ Archived - ML powered analytics engine for anomaly/outlier detection and root cause analysis.
* [Anomaly Detection in Prometheus Metrics](https://github.com/AICoE/prometheus-anomaly-detector) ⚠️ Archived - Prototype for a Prometheus Anomaly Detector (PAD) which can be deployed on OpenShift. The PAD is a framework to deploy a metric prediction model to detect anomalies in prometheus metrics.
* [Project Scorpio](https://github.com/AICoE/log-anomaly-detector) ⚠️ Archived - Log Anomaly Detector.
* [PySAD](https://github.com/selimfirat/pysad) ⭐ 323 | 🐛 1 | 🌐 Python | 📅 2026-12-02 - Python library for anomaly detection on streaming data, with online detectors that update one sample at a time.
* [observability-mcp](https://github.com/ThoTischner/observability-mcp) ⭐ 7 | 🐛 9 | 🌐 TypeScript | 📅 2026-12-02 - Cross-signal anomaly detection (z-score) over Prometheus metrics and Loki logs, exposed to AI agents through the Model Context Protocol. Pluggable connectors for additional backends, weighted health scoring, Web UI, and an ArtifactHub-listed Helm chart.
* [Banshee](https://github.com/bbotte/banshee-detection_system) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2016-04-22 - Real-time anomalies(outliers) detection system for periodic metrics.
* [Failure Mode and Effects Analysis (FMEA)](https://asq.org/quality-resources/fmea) - Documents current knowledge and actions about the risks of failures, for use in continuous improvement.
* [Prophet](https://facebook.github.io/prophet/) - Forecasting procedure implemented in R and Python. It is fast and provides completely automated forecasts that can be tuned by hand by data scientists and analysts.
* [Anomaly Detection Toolkit (ADTK)](https://adtk.readthedocs.io/en/stable/) - Python package for unsupervised / rule-based time series anomaly detection.
* [OpenSRE.in](https://opensre.in/) - Open-source (Apache-2.0), self-hosted AI SRE agent that queries Prometheus, Grafana, Datadog, Elasticsearch, Loki, Jaeger and other backends to investigate incidents and recalls similar past investigations from memory.

## 10. LLM & AI Observability

As LLMs and AI agents become core to modern applications, observability for these systems has emerged as a discipline of its own. Unlike traditional APM, LLM observability focuses on **prompt tracing**, **token & cost tracking**, **evaluation & quality metrics**, and **agent workflow debugging**.

### Platforms

* [Langfuse](https://github.com/langfuse/langfuse) ⭐ 38,126 | 🐛 1,245 | 🌐 TypeScript | 📅 2026-12-02 - Open source LLM engineering platform for observability, metrics, evals, prompt management and datasets. Integrates with OpenTelemetry, LangChain, OpenAI SDK, LiteLLM, and more.
* [Opik](https://github.com/comet-ml/opik) ⭐ 23,550 | 🐛 246 | 🌐 Java | 📅 2026-12-02 - Debug, evaluate, and monitor LLM applications, RAG systems, and agentic workflows with comprehensive tracing, automated evaluations, and production-ready dashboards.
* [Arize Phoenix](https://github.com/Arize-ai/phoenix) ⭐ 12,524 | 🐛 1,261 | 🌐 Python | 📅 2026-12-02 - Open-source AI observability platform for tracing, evaluation, datasets, experiments, prompt management and playground. Built on OpenTelemetry with Python and TypeScript support.
* [Bifrost](https://github.com/maximhq/bifrost) ⭐ 10,166 | 🐛 1,721 | 🌐 Go | 📅 2026-12-02 - Go-native, OpenAI-compatible AI gateway with multi-provider routing, automatic failover, load balancing, and built-in logs, metrics, and tracing for LLM applications.
* [Helicone](https://github.com/Helicone/helicone) ⭐ 6,301 | 🐛 201 | 🌐 TypeScript | 📅 2026-11-26 - Open source LLM observability platform and AI Gateway. One line of code to monitor, evaluate, and experiment across 100+ providers.
* [Agenta](https://github.com/Agenta-AI/agenta) ⭐ 4,960 | 🐛 302 | 🌐 TypeScript | 📅 2026-12-02 - Open-source LLMOps platform for prompt playground, prompt management, LLM evaluation, and observability.
* [Latitude](https://github.com/latitude-dev/latitude-llm) ⭐ 4,764 | 🐛 41 | 🌐 TypeScript | 📅 2026-12-02 - Open-source LLM observability and evaluation platform. Traces, monitors, and evaluates AI agents in production, clusters failures into issues, and generates evals from real-world failures. Built on OpenTelemetry with OpenInference and OpenLLMetry support.
* [Pydantic Logfire](https://github.com/pydantic/logfire) ⭐ 4,576 | 🐛 247 | 🌐 Python | 📅 2026-12-02 - AI observability platform for production LLM and agent systems. Built on OpenTelemetry with first-class Pydantic AI support.
* [Laminar](https://github.com/lmnr-ai/lmnr) ⭐ 3,540 | 🐛 203 | 🌐 TypeScript | 📅 2026-12-02 - Open-source observability and analytics platform purpose-built for AI agents. Built in Rust for performance.
* [OpenLIT](https://github.com/openlit/openlit) ⭐ 3,127 | 🐛 173 | 🌐 TypeScript | 📅 2026-12-02 - OTel-native observability and evals for LLMs and GPUs.
* [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) ⭐ 1,269 | 🐛 3 | 🌐 TypeScript | 📅 2026-10-01 - Record, replay and fork runs of coding agents (Claude Code, Codex, opencode, Qwen Code, Cursor and others). Captures below the harness at the process and socket boundary, so model traffic, shell exit codes, per-turn file changes and MCP JSON-RPC share one timeline. Replays a recording offline with the network off, or forks it from a checkpoint onto a different model. Node, Apache-2.0.
* [Langtrace](https://github.com/Scale3-Labs/langtrace) ⭐ 1,239 | 🐛 2 | 🌐 TypeScript | 📅 2025-11-17 - Open source OpenTelemetry-based observability for LLM applications.
* [Speakeasy control plane](https://github.com/speakeasy-api/gram) ⭐ 282 | 🐛 281 | 🌐 Go | 📅 2026-12-02 - MCP gateway and agent observability platform with tool-call audit logs, identity-enriched telemetry, and OpenTelemetry ingestion and export.
* [Heron](https://github.com/Netis/heron) ⭐ 112 | 🐛 1 | 🌐 Rust | 📅 2026-11-30 - Passive, SDK-free observability for LLM and agent traffic. Reconstructs agent turns and service topology from post-TLS HTTP on the wire — no SDK and no proxy in the request path. Decodes OpenAI/Anthropic/Gemini, folds multi-leg proxy hops, auto-classifies vLLM/SGLang/Ollama backends. Single static binary with embedded console, Apache-2.0.
* [Nika](https://github.com/supernovae-st/nika) ⭐ 101 | 🐛 36 | 🌐 Rust | 📅 2026-12-02 - Workflow engine for AI where observability is built into the runtime: every run emits a typed event stream and a hash-chained, tamper-evident trace (`nika trace verify` · `nika trace show`), with static cost floors before the run and per-task cost rows after. Local-first, single Rust binary, AGPL.
* [SourceryKit](https://github.com/ProvablyAI/sourcerykit) ⭐ 21 | 🐛 14 | 🌐 Python | 📅 2026-12-01 - Observability and governance for AI agent egress. Logs every outbound request and MCP handoff and verifies each against a source of truth with a zero-knowledge proof, blocking anything not on the trusted allow-list. Python SDK (source-available) with a hosted verification backend.
* [Vessel](https://github.com/spenceclark/Vessel) ⭐ 8 | 🐛 6 | 🌐 C# | 📅 2026-11-30 - Local-first reverse proxy for LLM traffic (Ollama, OpenAI-compatible, Anthropic Messages). Captures requests and responses byte-for-byte to local SQLite with full-text search, TTFT and token metrics, warnings for truncation, cold loads and fumbled tool calls, and replay across models. No SDK; single binary.
* [Lookspan](https://github.com/JoniMartin27/lookspan) ⭐ 7 | 🐛 3 | 🌐 TypeScript | 📅 2026-12-02 - Local-first observability for AI agents. One command (`npx lookspan`) runs a dashboard with traces, a timeline/waterfall view, cost tracking, replay & LLM-as-judge, and datasets. MCP-native, with OpenAI/Anthropic drop-ins and an OpenTelemetry receiver — all data stays on your machine.
* [Vobo](https://github.com/getbeton/vobo) ⭐ 6 | 🐛 1 | 🌐 TypeScript | 📅 2026-11-09 - Open-source human review for AI output. Anchored comments and a hashed evidence chain. Self-hostable.
* [Seerlens](https://github.com/eladser/seerlens) ⭐ 4 | 🐛 0 | 🌐 C# | 📅 2026-12-01 - Local-first, .NET-first observability and evals for LLM apps. Live tracing, cost in dollars against a budget, CI-gateable evals, and agent/MCP tool-call scoring. Built on OpenTelemetry with .NET, Python and JS SDKs.
* [YYLO Benchmark](https://github.com/yylo-dev/yylo-benchmark) ⭐ 2 | 🐛 6 | 🌐 TypeScript | 📅 2026-11-02 - Isolated evaluation layer for agent runs. Normalizes every case into one attempt contract, runs each candidate in a private fresh-repository workspace, and evaluates retained evidence with ordered deterministic and/or LLM profiles; workspace receipts, repository manifests, and terminals stay hash-linked, and records are immutable. Installs via npm as @yylo/benchmark.
* [MCPOp](https://github.com/jangtrinh/mcpop) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-10-20 - Stdio proxy for MCP servers that records JSON-RPC traffic to local SQLite and flags repeated failed tool calls, arguments that break the tool schema, and slow calls, with a localhost dashboard and replay of recorded calls. Single Go binary, source-available (PolyForm Shield 1.0.0).
* [agent-watch](https://github.com/soul-sol/agent-watch) ⭐ 0 | 🐛 0 | 🌐 Shell | 📅 2026-09-17 - POSIX shell monitor that classifies background Claude Code and Codex jobs from process, exit-code, and log-tail signals, with credential-free transport preflight.
* [Tuning Engines](https://www.tuningengines.com/) - AI control and observability layer for model, MCP, skill, workflow, policy, approval, state-reference, and outcome traces, with cost analytics and governed OpenAI-compatible routing.
* [Traccia](https://traccia.ai) - Open-source observability and governance platform for AI agents. Integrates with OpenAI Agents SDK, CrewAI, LangChain, Claude Code, and more.
* [Respan](https://www.respan.ai/) - Full-stack AI engineering platform for tracing agent workflows, evals with custom graders, prompt management, and an AI gateway routing 250+ models. Supports OTLP ingestion and framework integrations (OpenAI Agents SDK, Vercel AI, LangGraph, Mastra).
* [Voight](https://voight.xyz) - Real-time LLM observability platform. Drop-in SDK wrappers for OpenAI, Anthropic, Vercel AI SDK + hooks for Claude Code and Cursor capture prompts, tokens, cache reads, tool calls, cost, latency, and errors. OpenTelemetry-compatible via `otel: true` opt-in.
* [telemetry.dev](https://telemetry.dev) - OpenTelemetry-native observability for LLM and agent apps: per-span tokens, cost, latency, and errors from any OTLP exporter.
* [Rius](https://www.glassflow.ai/rius) - Managed OpenTelemetry-native observability for AI agents from GlassFlow. Traces LLM calls, tool calls and agent steps with cost per call, alerts on recurring errors, swallowed errors and tool loops, and traces Claude Code, Codex and Cursor sessions. Ingests plain OTLP and normalizes OpenTelemetry GenAI, OpenLLMetry, OpenInference and Vercel AI SDK spans. MIT SDKs (Python, TypeScript) with a hosted backend.

### Instrumentation & SDKs

* [OpenLLMetry](https://github.com/traceloop/openllmetry) ⭐ 7,564 | 🐛 887 | 🌐 Python | 📅 2026-12-02 - Open-source observability for LLM applications, based on OpenTelemetry.
* [MyScale Telemetry](https://github.com/myscale/myscale-telemetry) ⭐ 55 | 🐛 4 | 🌐 Python | 📅 2025-01-02 - Tool designed to enhance the observability of LLM applications by capturing trace data from LangChain-based applications and storing it in MyScaleDB or ClickHouse.
* [BrowserTrace](https://github.com/aaronlab/browsertrace) ⭐ 6 | 🐛 19 | 🌐 Python | 📅 2026-05-14 - Local-first trace viewer for AI browser-agent failures, capturing screenshots, URLs, actions, model I/O, status, errors, and public-safe HTML exports.
* [spantruth](https://github.com/Plexito-de/spantruth) ⭐ 5 | 🐛 11 | 🌐 Python | 📅 2026-12-02 - Checks whether LLM instrumentation reports the truth. A local fake provider serves OpenAI and Anthropic responses, including streams, prompt-cache hits, 429s and dropped connections, to OpenLLMetry, OpenInference and the OpenTelemetry GenAI instrumentation, and spantruth compares the token counts, models and errors on their spans, and whether each span ends, with what was sent. Apache-2.0.
* [Cognipeer Observability](https://github.com/Cognipeer/cognipeer-observability) ⭐ 0 | 🐛 1 | 🌐 TypeScript | 📅 2026-11-12 - Python and TypeScript packages that send traces, tool calls, token usage, cost and latency from agent frameworks such as LangChain, LangGraph and OpenAI Agents, and from OpenTelemetry-instrumented agents, to Cognipeer Console.

### Cost & Usage Tracking

* [Manifest](https://github.com/mnfst/manifest) ⭐ 7,670 | 🐛 55 | 🌐 TypeScript | 📅 2026-12-02 - Open-source real-time cost observability for AI agents. Tracks tokens, costs, messages, and model usage. Self-hostable, privacy-focused, and OTLP-native.
* [onWatch](https://github.com/onllm-dev/onwatch) ⭐ 778 | 🐛 11 | 🌐 Go | 📅 2026-12-02 - Open-source Go CLI that tracks AI API quota usage across 7 providers. Background daemon with SQLite storage, Material Design 3 web dashboard, and zero telemetry.
* [agenttrace](https://github.com/luoyuctl/agenttrace) ⭐ 159 | 🐛 5 | 🌐 Rust | 📅 2026-11-30 - TUI observability for AI coding agents. Tracks cost, tokens, tool failures, anomalies, health, and CI gates across Claude Code, Codex, Gemini CLI, Aider, and Cursor exports.
* [ax](https://github.com/Necmttn/ax) ⭐ 124 | 🐛 68 | 🌐 TypeScript | 📅 2026-11-28 - Local telemetry for AI coding agents.
* [Preflight](https://github.com/newrelic-experimental/preflight) ⭐ 69 | 🐛 103 | 🌐 TypeScript | 📅 2026-12-02 - Local-first observability for AI coding assistants. Captures every tool call (reads, edits, commands, searches), tracks USD cost per session/day/week and per model, scores efficiency, and detects anti-patterns (re-reads, blind edits, stuck loops) on a live local dashboard. Offline by default, Apache-2.0; optional New Relic backend for team rollups and alerting. Works with Claude Code, Cursor, Windsurf, Copilot, Zed, Continue.dev, and Amazon Q.
* [Caprock](https://github.com/dspv/caprock) ⭐ 58 | 🐛 10 | 🌐 Go | 📅 2026-12-02 - Local dashboard for Claude Code, Codex, OpenCode and Gemini CLI sessions. Shows live activity, token cost per repository and per model at API list prices, the 5-hour and weekly plan-limit windows, and alerts when a session repeats the same tool call; everything the agent wrote is searchable across sessions. Single Go binary with SQLite, loopback only, no telemetry, Apache-2.0.
* [burn0](https://github.com/burn0-dev/burn0) ⭐ 45 | 🐛 3 | 🌐 TypeScript | 📅 2026-08-06 - Open-source Node.js cost observability with one import. Auto-detects and tracks per-request costs for 50+ services (LLMs, SaaS, databases) via HTTP interception. Sub-millisecond overhead, local-first with optional cloud dashboard.
* [whatbroke](https://github.com/arthi-arumugam-git/whatbroke) ⭐ 21 | 🐛 1 | 🌐 TypeScript | 📅 2026-09-28 - CLI that diffs an AI agent's behavior between two runs: dropped or added tool calls, changed arguments and outputs, cost and latency. Imports OTLP GenAI span exports, Langfuse and LangSmith dumps. npx-installable, MIT.
* [Aether](https://github.com/connectchiragg/aether) ⭐ 10 | 🐛 0 | 🌐 Rust | 📅 2026-09-12 - Local observability TUI for Claude Code and Codex. Tracks context, cost, tokens, duration, tools, compactions, agents, code changes, and per-request input attribution from provider-local session files.
* [Weckr](https://github.com/Ghiles3232/weckr-sdks) ⭐ 8 | 🐛 7 | 🌐 TypeScript | 📅 2026-10-19 - Cost and margin attribution per end customer rather than per session. SDK wrappers for OpenAI, Anthropic, Gemini and Kimi tag each call with a user id, feature and plan; cost is recomputed server-side from token counts and compared against that user's plan price, and per-plan caps block or downgrade a call before the provider bills for it. Prompts and responses are never transmitted. MIT SDKs (TypeScript, Python) with a hosted backend.
* [grafana-llmops-forge](https://github.com/alebgl77/grafana-llmops-forge) ⭐ 2 | 🐛 4 | 🌐 Python | 📅 2026-11-15 - CLI that generates AI/LLM observability dashboards from an existing Grafana, covering FinOps by provider, agents/RAG, and EU AI Act governance. Zero-dependency.

## 11. GPU Observability

As GPU workloads become central to AI/ML production systems, observability at the GPU level has emerged as a discipline of its own. Unlike traditional APM, GPU observability focuses on **CUDA tracing**, **causal chain analysis** linking host kernel events to GPU latency, and **zero-config eBPF instrumentation** for always-on production use.

* [NVTOP](https://github.com/Syllo/nvtop) ⭐ 11,190 | 🐛 93 | 🌐 C | 📅 2026-12-01 - Task monitor for GPUs and accelerators, similar to htop. Multi-vendor support: NVIDIA, AMD, Intel, Apple, Huawei Ascend, Qualcomm Adreno and more.
* [nvitop](https://github.com/XuehaiPan/nvitop) ⭐ 7,274 | 🐛 25 | 🌐 Python | 📅 2026-12-02 - Interactive NVIDIA GPU process viewer with rich Python API. Ships nvitop-exporter for Prometheus metrics and Grafana dashboards, plus ResourceMetricCollector API for custom monitoring and ML framework callbacks.
* [NVIDIA DCGM Exporter](https://github.com/NVIDIA/dcgm-exporter) ⭐ 1,948 | 🐛 129 | 🌐 Go | 📅 2026-12-01 - Official NVIDIA Prometheus exporter for GPU metrics via DCGM. Kubernetes-native with Helm support, Grafana dashboards, per-process GPU metrics, MIG support, and TLS/auth.
* [nvidia\_gpu\_exporter](https://github.com/utkuozdemir/nvidia_gpu_exporter) ⭐ 1,606 | 🐛 7 | 🌐 Go | 📅 2026-12-02 - Lightweight Prometheus exporter for NVIDIA GPUs using nvidia-smi. No DCGM or C bindings required. Works on Linux and Windows with auto-discovered metric fields and Grafana dashboard.
* [HomeLab Monitor](https://github.com/SikamikanikoBG/homelab-monitor) ⭐ 246 | 🐛 36 | 🌐 Python | 📅 2026-12-02 - Self-hosted dashboard that shows which Docker container is actually holding the GPU - per-container VRAM attribution, not just total utilization. Also covers host vitals, Docker health, systemd services, and multiple machines over SSH. MIT license.
* [piqc](https://github.com/paralleliq/piqc) ⭐ 31 | 🐛 16 | 🌐 Python | 📅 2026-12-02 - Model-aware GPU waste scanner for Kubernetes inference clusters. Detects tier misplacement, idle capacity, OOM risk, and CPU:GPU imbalance, each quantified in dollars. Read-only, deploys as a Kubernetes Job.
* [AI observability pack](https://github.com/lbarrosby/ai-observability-pack) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-11-07 - Grafana dashboards, Prometheus alerts and Zabbix templates for self-hosted AI inference: vLLM, SGLang, llama.cpp, TEI, Triton, NVIDIA DCGM, Volcano, KServe, Ray Serve, LiteLLM, Qdrant and Weaviate.
* [Denpex Xid reference](https://denpex.com/xid) - NVIDIA Xid lookup and evidence checks for GPU incident investigation, with links to vendor guidance.

## 12. Application Performance Monitoring Solutions (APM)

* [Zabbix](https://github.com/zabbix/zabbix) ⭐ 6,639 | 🐛 115 | 🌐 Go Template | 📅 2026-12-02 - Real-time monitoring of IT components and services, such as networks, servers, VMs, applications and the cloud.
* [DeepFlow](https://github.com/deepflowio/deepflow) ⭐ 4,333 | 🐛 305 | 🌐 Go | 📅 2026-12-02 - Implemented Zero Code data collection with eBPF for metrics, distributed tracing, request logs and function profiling, and is further integrated with SmartEncoding to achieve Full Stack correlation and efficient access to all observability data.
* [DataBuff](https://github.com/databufflabs/databuff) ⭐ 728 | 🐛 12 | 🌐 Java | 📅 2026-10-06 - Open-source AI-native OpenTelemetry APM with an LLM-powered multi-agent workspace for querying traces, service topology, RED metrics, and alerts in natural language.
* [servicenow - Cloud Observability](https://www.servicenow.com/products/observability.html) - Gain AI-powered insights to detect and quickly respond to changes in cloud-native and monolithic applications.
* [coroot](https://coroot.com/) - Open-source eBPF-based observability tool that turns telemetry data into actionable insights, helping you identify and resolve application issues quickly.
* [robusta](https://home.robusta.dev/) - Unified Kubernetes  monitoring, observability, and operations.
* [Odigos](https://odigos.io/) - Production context platform for observability, security, and coding-agent workflows.
* [Kloudfuse](https://www.kloudfuse.com/) - Single unified observability platform for metrics, events, logs and traces.
* [Aspecto](https://www.aspecto.io/) - Troubleshoot performance bottlenecks and errors within your microservices.
* [Circonus](https://www.circonus.com/) - Unified platform for monitoring and analyzing all of your metrics, infrastructure, and applications.

<!--lint ignore double-link-->

* [SigNoz](https://github.com/SigNoz/signoz) ⭐ 32,779 | 🐛 1,665 | 🌐 TypeScript | 📅 2026-12-02 - Monitor your applications and troubleshoot problems in your deployed applications, an open-source alternative to DataDog, New Relic, etc.
* [OpenObserve](https://github.com/openobserve/openobserve) ⭐ 23,254 | 🐛 294 | 🌐 TypeScript | 📅 2026-12-02 - Open source observability platform for logs, metrics, traces and RUM, shipped as a single binary that stores data as Parquet on object storage.
* [Pinpoint](https://github.com/pinpoint-apm/pinpoint) ⭐ 13,877 | 🐛 470 | 🌐 Java | 📅 2026-12-02 - APM (Application Performance Management) tool for large-scale distributed systems written in Java / PHP/PYTHON.
* [Falcon Plus](https://github.com/open-falcon/falcon-plus) ⚠️ Archived - An open-source and enterprise-level monitoring system.
* [Hubble](https://github.com/cilium/hubble) ⭐ 4,403 | 🐛 43 | 🌐 Makefile | 📅 2026-12-02 - Network, Service & Security Observability for Kubernetes.
* [Datav](https://github.com/datav-io/datav) ⭐ 3,961 | 🐛 46 | 🌐 TypeScript | 📅 2025-03-04 - A modern apm solution for enterprise, an open-source alternative to DataDog, New Relic, etc.
* [Scouter](https://github.com/scouter-project/scouter) ⭐ 2,180 | 🐛 19 | 🌐 Java | 📅 2026-11-01 - Open source APM (Application Performance Management) tool.
* [Cloudprober](https://github.com/google/cloudprober) ⚠️ Archived - An active monitoring software to detect failures before your customers do.
* [Soda Sql](https://github.com/sodadata/soda-sql) ⚠️ Archived - Data profiling, testing, and monitoring for SQL accessible data.
* [Epure](https://github.com/epure-sh/epure) ⭐ 12 | 🐛 13 | 🌐 TypeScript | 📅 2026-12-01 - Error tracking that keeps your Sentry SDK (change the DSN). Errors only, Rust + PostgreSQL, AGPL-3.0.
* [OpenFault](https://github.com/OpenFault/openfault) ⭐ 11 | 🐛 0 | 🌐 Rust | 📅 2026-11-29 - Self-hosted, Sentry-compatible error tracker. One container, SQLite, MCP-first.
* [Epsagon](https://github.com/epsagon) - Application Monitoring Built for Containers and Serverless.
* [Chronosphere](https://chronosphere.io/) - Scalable, reliable, and customizable monitoring solution built for cloud-native applications.
* [Centreon](https://www.centreon.com/) - Business-aware and AIOps-ready IT Monitoring.
* [catchpoint](https://www.catchpoint.com/) - From the edge to the cloud, our proactive observability platform gives you the power to fix problems before your users notice.
* [Blue Matador](https://www.bluematador.com/) - Easiest and fastest way to monitor your cloud environments on the market.
  Just provide your read-only credentials and start getting insights in minutes.
* [Aternity](https://www.aternity.com/application-performance-monitoring/) - Simplified high-definition APM visibility leveraging Real User Monitoring, Synthetic Monitoring, and OpenTelemetry, that is scalable, easy to use and deploy, and unifies insights across end users, applications, networks, and the cloud-native ecosystem.
* [AppOptics](https://www.appoptics.com/) - Continuous monitoring built to scale with your applications for less downtime and lower resource usage.
* [Pixie](https://docs.px.dev/) - Open source observability tool for Kubernetes applications. Pixie uses eBPF to automatically capture telemetry data without the need for manual instrumentation.
* [swagger-stats](https://swaggerstats.io/) - API Telemetry and APM.
* [Last9](https://last9.io/) - OpenTelemetry-native observability platform for APM, metrics, logs, and traces, built to handle high-cardinality telemetry at scale.
* [SkyWalking](https://skywalking.apache.org/) - Application performance monitor tool for distributed systems, especially designed for microservices, cloud native and container-based (Docker, Kubernetes, Mesos) architectures.
* [dynatrace APM](https://www.dynatrace.com/platform/application-performance-monitoring/) - Best-in-class APM from the category leader. Ensure application performance, innovate faster, collaborate efficiently, and deliver more value with dramatically less effort.
* [Elastic APM](https://www.elastic.co/es/apm) - Application performance monitoring system built on the Elastic Stack.
* [DataDog](https://www.datadoghq.com/) - Unified Monitoring For Metrics, Traces, & Logs.
* [Middleware](https://middleware.io/) - Full stack observability solution with real-time monitoring and diagnostics.
* [Honeycomb](https://www.honeycomb.io/) - Give all software engineering teams the observability they need to eliminate toil and delight their users.
* [NewRelic](https://newrelic.com/) - Complete view of your applications and operating environment.
* [AppDynamics](https://www.appdynamics.com/) - Business and application performance monitoring.
* [Instrumental](https://instrumentalapp.com) - Real-time application and server monitoring.
* [Kamon apm](https://kamon.io/apm/) - Point and click to find the endpoints, database queries, and API calls that affect your user's experience.
* [Netdata](https://www.netdata.cloud/) - Troubleshoot slowdowns and anomalies in your infrastructure with thousands of per-second metrics, meaningful visualizations, and insightful health alarms with zero configuration.
* [Stagemonitor](https://www.stagemonitor.org/) - An open source solution to application performance monitoring for java server applications.
* [Checkmk Server](https://checkmk.com/) - Monitor your entire hybrid IT infrastructure.
* [Icinga](https://icinga.com/) - The Icinga stack spans six core strengths that cover all aspects of monitoring.
* [Sentry](https://sentry.io/welcome/) - From error tracking to performance monitoring, developers can see what actually matters, solve quicker, and learn continuously about their applications - from the frontend to the backend.
* [ForgeOps](https://getforgeops.net/) - Hosted error tracking with issue grouping, request traces, uptime checks and alerting, plus MIT-licensed SDKs for 20 languages and platforms.
* [Nagios](https://www.nagios.com/) - Computer system, network and infrastructure monitoring software application.
* [Sensu](https://sensu.io/) - The Observability Pipeline that delivers monitoring as code on any cloud.
* [Kieker](https://kieker-monitoring.net/) - Monitoring, analysis and tool integration.

<!--lint ignore double-link-->

* [rrweb](https://github.com/rrweb-io/rrweb) ⭐ 20,524 | 🐛 464 | 🌐 TypeScript | 📅 2026-12-02 - Open-source session replay library that records the DOM and user interactions as a typed JSON event stream and replays them. Powers the session replay features of Sentry, PostHog, Amplitude, and Highlight.
* [Micromegas](https://github.com/madesroches/micromegas) ⭐ 58 | 🐛 74 | 🌐 Rust | 📅 2026-11-27 - Unified observability stack for logs, metrics and traces: low-overhead instrumentation, OTLP ingestion to Parquet, SQL analytics via DataFusion and FlightSQL, and Grafana or notebook front ends.
* [Gotcha](https://github.com/OtezVikentiy/gotcha) ⭐ 46 | 🐛 0 | 🌐 Go | 📅 2026-11-29 - Self-hosted error tracking, distributed tracing, metrics, logs, profiling and uptime monitoring in a single Go binary on top of PostgreSQL and ClickHouse; accepts Sentry SDK and OTLP protocols. Apache-2.0.
* [Telemetry Tracker](https://github.com/Telemetry-Tracker/telemetry-tracker) ⭐ 35 | 🐛 63 | 🌐 TypeScript | 📅 2026-11-20 - Open-source, self-hostable error tracker for side projects and small teams, with grouped errors, source maps and alerts.
* [GenClass Runtime](https://github.com/genclass-dev/GenClass) ⭐ 12 | 🐛 18 | 🌐 TypeScript | 📅 2026-12-01 - Open-source browser library that reports race conditions in web apps while they happen (stale responses landing over newer data, duplicate submits, failure storms), each with its evidence, using a small on-device model; report-only by default. Anonymous diagnostics are on by default on public hosts, off on localhost, and turned off with `telemetry: false`.
* [Replayowl](https://github.com/replayowl/replayowl) ⭐ 2 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-22 - Open-source, self-hosted session replay that records DOM changes, masked input and console errors; the server runs as one Cloudflare Worker or one Node process and keeps recordings in your own S3-compatible bucket.
* [App Health](https://github.com/sass-maker/app-health) ⭐ 0 | 🐛 2 | 🌐 TypeScript | 📅 2026-12-02 - Privacy-first endpoint health for Node, Go, and OpenTelemetry services; projects only method, normalized route, status, duration, timestamp, and optional release into aggregate views.
* [Sematext Cloud](https://sematext.com/) - Infrastructure, log, and digital experience monitoring with service and log auto-discovery. Basic plan is free.
* [TraceKit](https://tracekit.dev) - Lightweight APM combining distributed tracing, live breakpoints, and session replay. Built on OpenTelemetry with SDKs for 13+ languages (frontend to backend).
* [Apitally](https://apitally.io) - API monitoring, analytics, and request logging for REST APIs, with lightweight open-source SDKs for Python, Node.js, Go, .NET, and Java.
* [groundcover](https://www.groundcover.com/) - eBPF-based observability platform for Kubernetes with logs, metrics, traces, and APM; deployed entirely inside the user's own cloud (BYOC) for data residency.
* [CoreDash](https://coredash.app) - Real user monitoring for Core Web Vitals (LCP, INP, CLS, TTFB, FCP) with element level attribution, phase breakdowns, LoAF data, and a built in MCP server for AI agents. EU hosted, GDPR compliant.
* [Muscula](https://muscula.com/) - Error tracking, centralized logging, uptime monitoring, and debugging platform with AI agent integration via Model Context Protocol (MCP) and CLI for modern applications and websites.
* [Maple](https://maple.dev/) - OpenTelemetry-native observability platform for traces, logs, and metrics, backed by ClickHouse, with dashboards, alerting, error tracking, service maps, and an MCP server. Source-available under FSL-1.1-ALv2, and runs as a single local binary with an embedded ClickHouse.
* [LogBrew](https://logbrew.co/) - Hosted error tracking, logs, traces, and metrics with native OTLP ingest, errors grouped into issues linked to their traces and logs, alert rules, and a hosted MCP server for coding agents.
* [CronAlive](https://cronalive.com) - Cron job heartbeat monitoring with HTTP uptime checks verified from a second region and TLS expiry alerts. Free plan includes 10 checks, 5-minute intervals and 30 days of history.
* [BetterDB Monitor](https://betterdb.com) - Monitoring for Valkey, Redis, and Dragonfly, with Prometheus and OpenTelemetry (OTLP) metrics export and OTLP ingest.
* [KittyTrace](https://kittytrace.com/) - Self-hosted error tracking that takes events from existing Sentry SDKs. Runs on your own Cloudflare account (Workers and D1) or on a Linux server with Docker, and has a CLI that lets coding agents read issues, events and stack traces. One-time license.

## 13. Service Mesh

* [Istio](https://istio.io/latest/docs/concepts/observability/) - Generates detailed telemetry for all service communications within a mesh.
* [Kiali](https://www.kiali.io/) - Observability console for Istio with service mesh configuration capabilities. It helps you to understand the structure of your service mesh by inferring the topology, and also provides the health of your mesh.

## 14. Observability as a Service

* [servicepilot](https://www.servicepilot.com/en/) - Modern monitoring platform.
* [Instana](https://www.ibm.com/es-es/products/instana) - IBM® Instana® Observability is the gold standard of incident prevention with automated full-stack visibility, 1-second granularity and 3 seconds to notify.

<!--lint ignore double-link-->

* [Epsagon](https://github.com/epsagon) - Application Monitoring Built for Containers and Serverless.
* [Mackerel](https://en.mackerel.io/) - A SaaS server monitoring service with an intuitive UI, optimized for the cloud era, that fosters a culture of team-based system monitoring/operation.
* [Grafana Cloud](https://grafana.com/products/cloud/?plcmt=nav-products-cta1\&cta=cloud) - Composable observability platform, integrating metrics, traces and logs with Grafana.
* [NexClipper](https://github.com/NexClipper) - Full stack visibility and intelligence for cloud native applications.
* [Sysdig Prometheus](https://sysdig.com/products/monitor/) - Cloud scale monitoring solution with full Prometheus compatibility.
* [WhaTap](https://whatap.io/en/) - Provides an integrated monitoring service for DevOps that analyzes application performance issue running on Kubernetes in real time.
* [CloudWatch](https://aws.amazon.com/es/cloudwatch/) - Observability of your AWS resources and applications on AWS and on-premises.
* [Nuberio](https://www.nuberio.com/audit) - Free AWS CloudWatch alarm audit for small teams. Hygiene score out of 100, missing and noisy alarms across 18 AWS services (RDS, Lambda, ECS, ALB), with alarm classification and top fixes — read-only scan, no credentials required.
* [Google Cloud Monitoring](https://cloud.google.com/monitoring) - Gain visibility into the performance, availability, and health of your applications and infrastructure.
* [Azure Monitor](https://azure.microsoft.com/en-us/services/monitor/#overview) - Full observability into your applications, infrastructure, and network.
* [Guance](https://www.guance.com) - China local "All in one" observability platform, it can integrate any open source collecting method.
* [Alibaba Cloud Logs Service](https://www.alibabacloud.com/es/product/log-service) - Complete real-time data logging service that has been developed by Alibaba Group.

<!--lint ignore double-link-->

* [Graylog Cloud](https://www.graylog.org/) - Seamless log data collection, faster analysis, and the answers you need when you need them.
* [humio](https://www.humio.com/) - Modern log management with streaming observability and affordable Unlimited Plans.
* [logdna](https://www.logdna.com/) - A comprehensive log solution to control all of your log data.
* [loggly](https://www.loggly.com/) - See it all in one place. Dozens of log sources, no proprietary agents.
* [SCALYR](https://www.scalyr.com/) - Log analytics - blazing fast at petabyte scale, feature rich at surprisingly low cost.
* [splunk](https://www.splunk.com/) - Extensible data platform powers unified security, full-stack observability and limitless custom applications.
* [sumo logic](https://www.sumologic.com/) - Reduce downtime with real-time alerting, dashboards, and machine-learning-powered analytics for all three types of telemetry — logs, metrics, and traces.
* [Tencent Cloud Log Service](https://cloud.tencent.com/product/cls) - Tencent is an internet service portal offering value-added internet, mobile, telecom, and online advertising services.
* [Geneos](https://www.itrsgroup.com/products/geneos) - Real-time monitoring for all your environments in one platform.
* [Levitate](https://last9.io/levitate-tsdb) - A Time Series Data Warehouse and Cloud Native Monitoring Solution.

<!--lint ignore double-link-->

* [Sematext Cloud](https://sematext.com/) - Infrastructure and log monitoring with service and log auto-discovery. Basic plan is free. Website uptime, API, and SSL certificate monitoring. Includes status pages and scriptable multi-page user transaction monitoring, etc.
* [Dash0](https://www.dash0.com/) - Modern OpenTelemetry Native Observability, built on CNCF Open Standards such as PromQL, Perses and OLTP with full cost control. Supports monitoring metrics, logs and traces. With dashboarding and alerting capabilities.
* [Uptrack](https://uptrack.app) - Uptime monitoring with 30-second checks on the free tier, consecutive-check alert confirmation (multi-region majority vote), hosted status pages, and a built-in MCP server for AI-agent-driven incident triage. HTTP, SSL, TCP, DNS, Ping, Heartbeat, and Cron monitors.
* [Rivana](https://rivana.io) - Storage-fleet monitoring for enterprise SSD/HDD fleets, tracking 10,000+ devices across thousands of hosts to surface latency and performance issues that generic monitoring and SMART alerts miss.
* [Yorker](https://yorkermonitoring.com) - OpenTelemetry-native synthetic monitoring. Runs HTTP and Playwright browser checks and forwards each run as enriched OTLP (anomaly scoring, third-party attribution, W3C traceparent) to any OTel backend.
* [Monitorable](https://monitorable.io/) - Hosted Linux server monitoring built on OpenTelemetry. An open-source Collector-based agent sends host, Docker, systemd and SMART disk metrics over OTLP, with alerting in the service.
* [Measure](https://measure.sh/) - Open-source mobile observability platform for monitoring and debugging crashes, ANRs, and performance issues across Android, iOS, Flutter, React Native, and Kotlin Multiplatform.
* [Axiom](https://axiom.co/) - Modern machine data platform for high-volume OpenTelemetry logs, traces, metrics and other event data. Petabyte-scale, schema-less ingest on a fully managed event store.

## 15. Examples and Sandboxes

* [Spring PetClinic Sample Application](https://github.com/spring-petclinic/spring-petclinic-microservices) ⭐ 2,249 | 🐛 10 | 🌐 Java | 📅 2026-12-02 - Distributed version of the Spring PetClinic Sample Application built with Spring Cloud.
* [FastAPI with Observability](https://github.com/Blueswen/fastapi-observability) ⭐ 1,123 | 🐛 6 | 🌐 Python | 📅 2026-04-12 - Docker ready. Telemetry FastAPI application with three pillars of observability: Traces (Tempo), Metrics (Prometheus), Logs (Loki) on Grafana through OpenTelemetry and OpenMetrics. Using examplar for cross querying between traces, metrics and logs.
* [Prod Forge Backend](https://github.com/prod-forge/backend) ⭐ 484 | 🐛 16 | 🌐 TypeScript | 📅 2026-11-27 - NestJS reference API with a local Prometheus, Loki, Tempo and Grafana stack on Docker Compose, structured logs with trace IDs and a script that verifies the pipeline end to end.
* [Grafana tns](https://github.com/grafana/tns) ⭐ 241 | 🐛 28 | 🌐 Jsonnet | 📅 2026-11-30 - Observability Demo App.
* [Forge](https://github.com/reliant-labs/forge) ⭐ 13 | 🐛 51 | 🌐 Go | 📅 2026-12-02 - Open-source Go + React framework and CLI with OpenTelemetry built in. `forge env up dev` starts a local OTel Collector, ClickHouse and HyperDX already receiving traces, metrics and logs, and `forge obs check` judges each deploy against its own telemetry.
* [OpenChainBench](https://github.com/ChainBench/OpenChainBench) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - Open benchmark stack for Blockchain RPC providers. Multi-region harnesses scrape live tx-landing, latency and finality metrics; Next.js front-end exposes the dashboards and the raw Prometheus data ([website](https://openchainbench.com)).
* [My Observability Sandbox](https://github.com/adriannovegil/observability-sandbox) ⭐ 9 | 🐛 0 | 🌐 Shell | 📅 2023-04-03 - Get up and running with Prometheus, Thanos, Grafana, and more using Docker and Docker Compose.
* [Node.js boilerplate app (JavaScript)](https://github.com/Olivr/app-node-js) ⭐ 4 | 🐛 22 | 🌐 JavaScript | 📅 2026-04-15 - Docker and Kubernetes ready. Observability (logs, metrics, traces) included.
* [My Spring PetClinic Sample Application](https://github.com/adriannovegil/spring-petclinic-microservices-sre) ⭐ 2 | 🐛 0 | 🌐 Java | 📅 2022-07-07 - My fork of the official repository.

## 16. References

* <https://github.com/crazy-canux/awesome-monitoring> ⭐ 758 | 🐛 28 | 🌐 Go | 📅 2025-02-25
* <https://github.com/Enapiuz/awesome-monitoring> ⭐ 440 | 🐛 17 | 📅 2026-12-01
* [My Awesome Chaos Engineering Repo ;-)](https://github.com/adriannovegil/awesome-chaos-engineering) ⭐ 48 | 🐛 1 | 🌐 Makefile | 📅 2026-10-17
* [My Awesome SRE Repo ;-)](https://github.com/adriannovegil/awesome-sre) ⭐ 15 | 🐛 3 | 📅 2026-11-06
* [My Awesome Profiling Repo ;-)](https://github.com/adriannovegil/awesome-profiling) ⭐ 13 | 🐛 0 | 📅 2026-09-28
* <https://speakerdeck.com/adriancole/observability-3-ways-logging-metrics-and-tracing>
* <https://landscape.cncf.io/>
* <https://www.influxdata.com/products/>

## 17. License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0)

## 18. Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

Thank you!

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-02._
