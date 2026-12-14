ARG GO_IMAGE=golang:1.26.12-trixie
FROM ${GO_IMAGE}

ENV REGISTRY_VERSION=v3.1.4 \
    REGISTRY_COMMIT=fc2200e74c2adf7378c96147770e1c13f1fb286f \
    LOCALSTACK_REVISION=1

ENV GO_MODULE_OVERRIDES="golang.org/x/net@v0.65.0 \
    golang.org/x/crypto@v0.61.0 \
    go.opentelemetry.io/otel/sdk/log@v1.48.0 \
    go.opentelemetry.io/otel/exporters/otlp/otlptrace@v1.48.0 \
    go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc@v1.48.0 \
    go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp@v1.48.0"

RUN apt-get update && apt-get install -y zip
WORKDIR /registries
COPY build-registries.sh .
CMD ["./build-registries.sh"]
