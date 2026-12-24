ARG BUILD_ARCH
# Upstream does not publish an official armv7 HA base image, so the base is
# assembled the same way the iHost fork does it: alpine minirootfs + s6
# overlay + bashio (see the layers of the published iHost image).
FROM alpine:3.22

ARG BUILD_ARCH
ARG BASHIO_VERSION=0.17.5
ARG S6_OVERLAY_VERSION=3.2.1.0
ARG Z2M_VERSION=2.14.4
ARG NODEJS_VERSION=22.24.0

SHELL ["/bin/ash", "-o", "pipefail", "-c"]

ENV LANG=C.UTF-8

# Base system: s6-overlay + bashio + tempio
RUN set -x \
    && apk update \
    && apk upgrade --no-cache \
    && apk add --no-cache \
        bash \
        bind-tools \
        ca-certificates \
        curl \
        jq \
        libstdc++ \
        tzdata \
        xz \
    && apk add --no-cache --virtual .build-deps \
        build-base \
        autoconf \
        git \
    && if [ "${BUILD_ARCH}" = "armv7" ]; then \
            export S6_ARCH="arm"; \
        elif [ "${BUILD_ARCH}" = "i386" ]; then \
            export S6_ARCH="i686"; \
        elif [ "${BUILD_ARCH}" = "amd64" ]; then \
            export S6_ARCH="x86_64"; \
        else \
            export S6_ARCH="${BUILD_ARCH}"; \
        fi \
    && curl -L -f -s "https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-${S6_ARCH}.tar.xz" \
        | tar Jxvf - -C / \
    && curl -L -f -s "https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-noarch.tar.xz" \
        | tar Jxvf - -C / \
    && curl -L -f -s "https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-symlinks-arch.tar.xz" \
        | tar Jxvf - -C / \
    && curl -L -f -s "https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-symlinks-noarch.tar.xz" \
        | tar Jxvf - -C / \
    && mkdir -p /etc/fix-attrs.d /etc/services.d \
    && mkdir -p /usr/src/bashio \
    && curl -L -f -s "https://github.com/hassio-addons/bashio/archive/v${BASHIO_VERSION}.tar.gz" \
        | tar -xzf - --strip 1 -C /usr/src/bashio \
    && mv /usr/src/bashio/lib /usr/lib/bashio \
    && ln -s /usr/lib/bashio/bashio /usr/bin/bashio \
    && apk del .build-deps \
    && rm -rf /usr/src/*

WORKDIR /app

# --- Zigbee2MQTT app layer (upstream Dockerfile recipe, armv7-capable) ---
RUN apk add --no-cache socat tini nodejs eudev \
    && curl --version \
    && curl -sL -o /app.tar.gz \
        "https://github.com/Koenkk/zigbee2mqtt/archive/${Z2M_VERSION}.tar.gz" \
    && tar xzf /app.tar.gz && rm /app.tar.gz \
    && mv "zigbee2mqtt-${Z2M_VERSION}" /appdir \
    && mkdir -p /app/dist \
    && echo "${Z2M_VERSION}" > /app/dist/.hash \
    && cd /appdir \
    && apk add --no-cache --virtual .z2m-buildtools npm make gcc g++ linux-headers udev git python3 \
    && npm install -g corepack@latest \
    && corepack enable && corepack prepare pnpm@10.14.0 --activate \
    && pnpm install --frozen-lockfile --unsafe-perm \
    && pnpm run build \
    && rm -rf node_modules \
    && pnpm install --frozen-lockfile --no-optional --unsafe-perm --prod \
    && rm -rf $(find ./node_modules/.pnpm/ -wholename "*/@serialport/bindings-cpp/prebuilds" -type d) \
    && pnpm rebuild @serialport/bindings-cpp \
    && cp -R node_modules /app/ \
    && cp -R dist /app/ \
    && echo "${Z2M_VERSION}" > /app/dist/.hash \
    && cp package.json LICENSE index.js /app/ \
    && cd / && rm -rf /appdir /root/.local/share/pnpm \
    && apk del .z2m-buildtools

COPY rootfs /

ENV NODE_ENV=production

HEALTHCHECK --interval=1m --timeout=3s --start-period=30s --start-interval=3s \
    CMD curl -f http://localhost:8099/

ENTRYPOINT ["/sbin/tini", "--", "/docker-entrypoint.sh"]
