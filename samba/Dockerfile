FROM alpine:3.25.0@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc
ARG APP_VERSION="4.23.8-r0"
RUN set -eu && \
    apk add --no-cache samba=${APP_VERSION} && \
    adduser -D -s /sbin/nologin share && \
    (echo "password"; echo "password") | smbpasswd -s -a share && \
    mkdir /share | chmod 0770 /share | chown share:share /share && \
    rm -rf /tmp/* /var/cache/apk/*

COPY --chmod=664 smb.conf /etc/samba/smb.conf

VOLUME /share
EXPOSE 445

HEALTHCHECK --interval=60s --timeout=10s CMD smbclient --configfile=/etc/samba/smb.conf -L localhost -U % -m SMB3 -t 5 -c "exit" > /dev/null 2>&1

ENTRYPOINT ["smbd", "-F", "--debug-stdout", "--no-process-group"]
