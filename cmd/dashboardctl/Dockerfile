FROM --platform=$BUILDPLATFORM ghcr.io/jdx/mise:2026.12.17-debian@sha256:8add90a63859b03ccc6a38ed2a0df5d862daf568bd50a816a00016a59cc379c4 AS builder
WORKDIR /src

COPY mise.toml ./
RUN --mount=type=cache,target=$MISE_CACHE_DIR \
   mise trust && mise install

COPY . .
RUN --mount=type=cache,target=/root/go/pkg \
    go mod download -x

ARG TARGETOS
ARG TARGETARCH

RUN --mount=type=cache,target=/go/pkg \
    --mount=type=cache,target=/root/.cache/go-build \
    task generate build GOOS=${TARGETOS} GOARCH=${TARGETARCH}

FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

RUN apk add --no-cache ca-certificates mailcap

RUN apk add --no-cache ca-certificates mailcap && \
    addgroup -g 1337 dashboardctl && \
    adduser -D -u 1337 -h /var/lib/dashboardctl -G dashboardctl dashboardctl

ENTRYPOINT ["/usr/bin/dashboardctl"]
CMD ["help"]

COPY --from=builder /src/bin/dashboardctl /usr/bin/dashboardctl
WORKDIR /var/lib/dashboardctl
USER dashboardctl
