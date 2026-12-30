# OpenTelemetry tracing (example)

A small OpenTelemetry Collector setup for learning, written from the public documentation. It has not been run on a cluster yet, and Flux does not deploy it: it is not listed in the root `kustomization.yaml`.

![How the example works](docs/architecture.svg)

- **Tail sampling:** waits 30 seconds for a trace to finish, then keeps every error, every trace slower than 1 second, and 10% of the rest.
- **Queue on disk:** if the tracing backend is down, traces wait on a volume and are sent when it returns.

## Limits

- One collector only. Tail sampling needs all spans of a trace in one place, so scaling out needs a first layer that routes by trace ID.
- A full queue still drops new data. Size the queue and the volume for the longest outage you want to survive.
- Spans waiting for a sampling decision are in memory, so a crash can lose those.

Docs: [tail sampling](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor) · [file storage](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/extension/storage/filestorage) · [queue and retry](https://github.com/open-telemetry/opentelemetry-collector/tree/main/exporter/exporterhelper)
