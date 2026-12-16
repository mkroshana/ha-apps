ARG BUILD_FROM=ghcr.io/hassio-addons/debian-base:9.5.1
# hadolint ignore=DL3006
FROM ${BUILD_FROM} AS base

FROM base AS builder

ARG NUT_VERSION=2.8.5
ARG LIBMODBUS_REF=e70f8c4a2ea91b30eafa0c8c68b99e2a69e5a1e8

# Patches applied to the NUT source before building
COPY patches /patches

# Setup builder
RUN \
    apt-get update \
    && apt-get install -y --no-install-recommends \
        autoconf \
        automake \
        build-essential \
        ca-certificates \
        curl \
        git \
        libltdl-dev \
        libsnmp-dev \
        libssl-dev \
        libusb-1.0-0-dev \
        libxml2-dev \
        libtool \
        patch \
        pkg-config \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Build NUT's libmodbus fork (rtu_usb branch, pinned commit) with USB support
RUN \
    mkdir -p /app /build/libmodbus \
    && cd /build/libmodbus \
    && git init \
    && git remote add origin https://github.com/networkupstools/libmodbus.git \
    && git fetch --depth 1 origin "${LIBMODBUS_REF}" \
    && git checkout FETCH_HEAD \
    && ./autogen.sh \
    && ./configure --prefix=/usr --with-libusb --disable-tests \
    && make -j"$(nproc)" \
    && make install \
    && make DESTDIR=/app install \
    && ldconfig

# Build NUT with USB + Modbus (using the custom libmodbus above)
RUN \
    cd /build \
    && NUT_FILENAME="nut-${NUT_VERSION}.tar.gz" \
    && NUT_DOWNLOAD_URL="https://github.com/networkupstools/nut/releases/download/v${NUT_VERSION}/${NUT_FILENAME}" \
    && curl -fsSL -O "${NUT_DOWNLOAD_URL}" \
    && curl -fsSL -O "${NUT_DOWNLOAD_URL}.sha256" \
    && sha256sum --check "${NUT_FILENAME}.sha256" \
    && tar -xzf "${NUT_FILENAME}" \
    && cd "${NUT_FILENAME%.tar.gz}" \
    && for nut_patch in /patches/*.patch; do \
        echo "Applying ${nut_patch}..." \
        && patch -p1 --batch --forward -i "${nut_patch}"; \
    done \
    && PKG_CONFIG_PATH=/usr/lib/pkgconfig ./configure \
        --prefix=/usr \
        --datadir=/usr/share/nut \
        --sysconfdir=/etc/nut \
        --with-drvpath=/usr/libexec/nut \
        --with-usb \
        --with-modbus \
        --with-snmp \
        --with-ssl \
    && make -j"$(nproc)" \
    && make DESTDIR=/app install \
    && LD_LIBRARY_PATH=/app/usr/lib /app/usr/libexec/nut/apc_modbus -V | tee /dev/stderr | grep -q "with USB support"

FROM base AS app

# Copy root filesystem
COPY rootfs /

# Ensure scripts remain executable regardless of host filesystem checkout mode
RUN chmod +x \
    /etc/cont-init.d/* \
    /etc/services.d/*/run \
    /etc/services.d/*/finish \
    /usr/bin/notify \
    /usr/bin/shutdownhost \
    /usr/bin/wall

# Copy NUT + libmodbus files
COPY --from=builder /app /

# Setup runtime dependencies and verify apc_modbus USB support
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        libltdl7 \
        libsnmp40t64 \
        libusb-1.0-0 \
        libxml2 \
        usbutils \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* \
    && ldconfig \
    && /usr/libexec/nut/apc_modbus -V | tee /dev/stderr | grep -q "with USB support"

# Suppress warnings related to s6 not supporting lifecycle notifications
ENV NUT_QUIET_INIT_UPSNOTIFY=true

# Build arguments
ARG BUILD_ARCH
ARG BUILD_DATE
ARG BUILD_DESCRIPTION
ARG BUILD_NAME
ARG BUILD_REF
ARG BUILD_REPOSITORY
ARG BUILD_VERSION

# Labels
LABEL \
    io.hass.name="${BUILD_NAME}" \
    io.hass.description="${BUILD_DESCRIPTION}" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="app" \
    io.hass.version=${BUILD_VERSION} \
    maintainer="Roshana Perera <@mkroshana>" \
    org.opencontainers.image.title="${BUILD_NAME}" \
    org.opencontainers.image.description="${BUILD_DESCRIPTION}" \
    org.opencontainers.image.vendor="mkroshana Home Assistant Apps" \
    org.opencontainers.image.authors="Dale Higgs <dale3h@addons.community>, Roshana Perera (@mkroshana)" \
    org.opencontainers.image.licenses="MIT" \
    org.opencontainers.image.url="https://github.com/${BUILD_REPOSITORY}" \
    org.opencontainers.image.source="https://github.com/${BUILD_REPOSITORY}" \
    org.opencontainers.image.documentation="https://github.com/${BUILD_REPOSITORY}/blob/main/nut_apc_modbus/DOCS.md" \
    org.opencontainers.image.created=${BUILD_DATE} \
    org.opencontainers.image.revision=${BUILD_REF} \
    org.opencontainers.image.version=${BUILD_VERSION}
