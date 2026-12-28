# syntax=docker/dockerfile:1

FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e AS libcap
WORKDIR /build
ARG LIBCAP_VERSION="v1.2.78"
ARG LIBCAP_COMMIT="06F4A09B9813579cbbfBC4138464f79870D8021d"

SHELL ["/bin/ash", "-eo", "pipefail", "-c"]
RUN apk add --no-cache git make build-base bash linux-headers \
    && git init \
    && git remote add origin https://git.kernel.org/pub/scm/libs/libcap/libcap.git \
    && git fetch --depth=1 origin "$LIBCAP_COMMIT" \
    && git checkout FETCH_HEAD \
    && make -C libcap \
    && gcc -static -I libcap/include progs/setcap.c libcap/libcap.a -o setcap

FROM rust:1.100.1-alpine@sha256:1906bb6dd3d6de828a5b0707f06fb35c1f1de4e79c3bceb0193df54e7caa6d32 AS builder
WORKDIR /build
ARG APP_VERSION="v1.9.0"
ARG APP_COMMIT="46ec9bb4d5b6cb24f814f5543d85b9138afb4cba"

SHELL ["/bin/ash", "-eo", "pipefail", "-c"]
RUN apk add --no-cache ca-certificates git \
    && git init \
    && git remote add origin https://github.com/pendulum-project/ntpd-rs.git \
    && git fetch --depth=1 origin "$APP_COMMIT" \
    && git checkout FETCH_HEAD \
    && sed -i "s/^debug = 2/strip = \"symbols\"\ncodegen-units = 1/" Cargo.toml \
    && rm -rf .cargo \
    && cargo build --locked --release --bin ntp-daemon \
    && cp target/release/ntp-daemon /build/ntp-daemon

FROM scratch
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/ca-certificates.crt
COPY --from=builder --chown=1000:1000 --chmod=500 build/ntp-daemon /ntp-daemon
COPY --chown=1000:1000 --chmod=400 ntp.toml /ntp.toml

USER 0
RUN --mount=type=bind,from=libcap,source=/build/setcap,target=/setcap \
    ["/setcap", "cap_sys_time=+ep", "/ntp-daemon"]

USER 1000:1000
EXPOSE 123/udp
ENTRYPOINT ["/ntp-daemon"]
CMD ["-c", "/ntp.toml"]
