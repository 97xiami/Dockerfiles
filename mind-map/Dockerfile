FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e AS builder
WORKDIR /src
ENV CFLAGS=" \
  -static                                 \
  -O2                                     \
  -flto                                   \
  -D_FORTIFY_SOURCE=2                     \
  -fstack-clash-protection                \
  -fstack-protector-strong                \
  -pipe                                   \
  -Wall                                   \
  -Werror=format-security                 \
  -Werror=implicit-function-declaration   \
  -Wl,-z,defs                             \
  -Wl,-z,now                              \
  -Wl,-z,relro                            \
  -Wl,-z,noexecstack                      \
"
RUN apk update \
    && apk add --no-cache git build-base \
    && git clone --single-branch --depth=1 https://github.com/emikulic/darkhttpd \
    && git clone --single-branch --depth=1 https://github.com/wanglin2/mind-map \
    && cd darkhttpd \
    && make darkhttpd \
    && strip darkhttpd

FROM scratch
COPY --from=builder /src/darkhttpd/darkhttpd /
COPY --from=builder /src/mind-map/index.html /mind-map/index.html
COPY --from=builder /src/mind-map/dist /mind-map/dist
EXPOSE 80
ENTRYPOINT ["/darkhttpd", "/mind-map"]
CMD ["--port", "80"]
