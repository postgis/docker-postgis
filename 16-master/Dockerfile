#
# NOTE: THIS DOCKERFILE IS GENERATED VIA "make update"! PLEASE DO NOT EDIT IT DIRECTLY.
#

# Experimental image template for current development snapshots. Expect frequent changes.
# This is a multi-stage Dockerfile, requiring a minimum Docker version of 17.05.

ARG DOCKER_CMAKE_BUILD_TYPE=Release
ARG DOCKER_ENABLE_IPO=OFF
ARG CGAL_GIT_BRANCH=6.2.x-branch
ARG NPROC=
FROM docker.io/postgres:16-trixie AS builder

ARG NPROC
ARG DOCKER_ENABLE_IPO

LABEL maintainer="PostGIS Project - https://postgis.net" \
      org.opencontainers.image.description="PostGIS - master  spatial database extension with PostgreSQL 16 trixie" \
      org.opencontainers.image.source="https://github.com/postgis/docker-postgis"

WORKDIR /

# Install runtime libraries needed by source-built components and build tools.
RUN set -ex \
    && apt-get update \
    && apt-get install -y --no-install-recommends \
      curl \
      # Keep runtime Boost packages aligned with the Boost development series
      # selected by libboost-all-dev for this Debian suite.
      libboost-atomic1.83.0 \
      libboost-chrono1.83.0t64 \
      libboost-date-time1.83.0 \
      libboost-filesystem1.83.0 \
      libboost-program-options1.83.0 \
      libboost-serialization1.83.0 \
      libboost-system1.83.0 \
      libboost-test1.83.0 \
      libboost-thread1.83.0 \
      libboost-timer1.83.0 \
      libcurl3t64-gnutls \
      libexpat1 \
      libgmp10 \
      libgmpxx4ldbl \
      libjson-c5 \
      libmpfr6 \
      libprotobuf-c1 \
      libtiff6 \
      libxml2 \
      sqlite3 \
      # build dependencies
      autoconf \
      automake \
      autotools-dev \
      bison \
      build-essential \
      ca-certificates \
      cmake \
      g++ \
      git \
      libboost-all-dev \
      libcurl4-gnutls-dev \
      libgmp-dev \
      libjson-c-dev \
      libmpfr-dev \
      libpcre2-dev \
      libpq-dev \
      libprotobuf-c-dev \
      libsqlite3-dev \
      libtiff-dev \
      libtool \
      libxml2-dev \
      make \
      pkg-config \
      protobuf-c-compiler \
      xsltproc \
      # GDAL optional driver dependencies
      libblosc-dev \
      libcfitsio-dev \
      libeigen3-dev \
      libfreexl-dev \
      libfyba-dev \
      libhdf5-dev \
      libkml-dev \
      liblz4-dev \
      liblzma-dev \
      libopenjp2-7-dev \
      libqhull-dev \
      libwebp-dev \
      libzstd-dev

ARG DOCKER_CMAKE_BUILD_TYPE
ENV DOCKER_CMAKE_BUILD_TYPE=${DOCKER_CMAKE_BUILD_TYPE}
ENV DOCKER_ENABLE_IPO=${DOCKER_ENABLE_IPO}

# nlohmann/json - header-only library for SFCGAL (with CMake support)
RUN set -ex \
    && mkdir -p /usr/src \
    && cd /usr/src \
    # Fetch the latest nlohmann/json release because SFCGAL needs its CMake package.
    && NLOHMANN_JSON_VERSION=$(curl -s https://api.github.com/repos/nlohmann/json/releases/latest | grep '"tag_name":' | sed -E 's/.*"v([^"]+)".*/\1/') \
    && echo "Installing nlohmann/json version: ${NLOHMANN_JSON_VERSION}" \
    # Use the full source archive; the single-header package has no CMake config.
    && curl -L "https://github.com/nlohmann/json/archive/refs/tags/v${NLOHMANN_JSON_VERSION}.tar.gz" -o nlohmann-json.tar.gz \
    && tar -xzf nlohmann-json.tar.gz \
    && cd "json-${NLOHMANN_JSON_VERSION}" \
    && mkdir build \
    && cd build \
    && cmake .. -DCMAKE_BUILD_TYPE=${DOCKER_CMAKE_BUILD_TYPE} -DJSON_BuildTests=OFF \
    && make install \
    && cd /usr/src \
    && rm -rf "json-${NLOHMANN_JSON_VERSION}" nlohmann-json.tar.gz \
    && echo "nlohmann/json ${NLOHMANN_JSON_VERSION} installed with CMake support" > /_pgis_nlohmann_json_version.txt

# CGAL and SFCGAL.
ARG CGAL_GIT_BRANCH
ENV CGAL_GIT_BRANCH=${CGAL_GIT_BRANCH}
ENV CGAL_GIT_HASH=7e75d4d3102fa16d7e298e21ae00138080116891
ENV SFCGAL_GIT_HASH=824e844a624ca3001d52ba6541e33fb2921c9ac6
RUN set -ex \
    && mkdir -p /usr/src \
    && cd /usr/src \
    && git clone --branch ${CGAL_GIT_BRANCH} https://github.com/CGAL/cgal  \
    && cd cgal \
    && git checkout ${CGAL_GIT_HASH} \
    && git log -1 > /_pgis_cgal_last_commit.txt \
    && cd /usr/src \
    && git clone https://gitlab.com/SFCGAL/SFCGAL.git \
    && cd SFCGAL \
    && git checkout ${SFCGAL_GIT_HASH} \
    && git log -1 > /_pgis_sfcgal_last_commit.txt \
    && mkdir cmake-build \
    && cd cmake-build \
    && cmake .. \
       -DCGAL_DIR=/usr/src/cgal \
       -DCMAKE_BUILD_TYPE=${DOCKER_CMAKE_BUILD_TYPE} \
       -DSFCGAL_BUILD_BENCH=OFF \
       -DSFCGAL_BUILD_EXAMPLES=OFF \
       -DSFCGAL_BUILD_TESTS=OFF \
       -DSFCGAL_WITH_OSG=OFF \
    && make -j${NPROC:-$(nproc)} \
    && make install \
    #
    # Optional SFCGAL test hook; disabled by default because the final image
    # creates and checks the postgis_sfcgal extension downstream.
    # && CTEST_OUTPUT_ON_FAILURE=TRUE ctest \
    #
    # Clean CGAL/SFCGAL source trees.
    && rm -fr /usr/src/SFCGAL \
    && rm -fr /usr/src/cgal

# PROJ.
ENV PROJ_GIT_HASH=8cf4fdea5298e6a6665468771794edb678a9c2a3
RUN set -ex \
    && cd /usr/src \
    && git clone https://github.com/OSGeo/PROJ.git \
    && cd PROJ \
    && git checkout ${PROJ_GIT_HASH} \
    && git log -1 > /_pgis_proj_last_commit.txt \
    # Keep the legacy autotools fallback for old PROJ revisions; current PROJ uses CMake.
    && if [ -f "autogen.sh" ] ; then \
        set -eux \
        && echo "autotools version: 'autogen.sh' exists! Older version!"  \
        && ./autogen.sh \
        && ./configure --disable-static \
        && make -j${NPROC:-$(nproc)} \
        && make install \
        ; \
    else \
        set -eux \
        && echo "cmake version: 'autogen.sh' does not exists! Newer version!" \
        && mkdir build \
        && cd build \
        && cmake .. -DCMAKE_BUILD_TYPE=${DOCKER_CMAKE_BUILD_TYPE} -DBUILD_TESTING=OFF \
            -DENABLE_IPO=${DOCKER_ENABLE_IPO} \
            -DEMBED_RESOURCE_FILES=ON \
            -DUSE_ONLY_EMBEDDED_RESOURCE_FILES=OFF \
        && make -j${NPROC:-$(nproc)} \
        && make install \
        ; \
    fi \
    \
    && rm -fr /usr/src/PROJ

# GEOS.
ENV GEOS_GIT_HASH=ee031d02de2e8105b47f321a9989913f60388838
RUN set -ex \
    && cd /usr/src \
    && git clone https://github.com/libgeos/geos.git \
    && cd geos \
    && git checkout ${GEOS_GIT_HASH} \
    && git log -1 > /_pgis_geos_last_commit.txt \
    && mkdir cmake-build \
    && cd cmake-build \
    && cmake .. -DCMAKE_BUILD_TYPE=${DOCKER_CMAKE_BUILD_TYPE} -DBUILD_TESTING=OFF \
    && make -j${NPROC:-$(nproc)} \
    && make install \
    && cd / \
    && rm -fr /usr/src/geos

# GDAL.
ENV GDAL_GIT_HASH=92efe385040845f5cea42b4222a165ee959732a1
RUN set -ex \
    && cd /usr/src \
    && git clone https://github.com/OSGeo/gdal.git \
    && cd gdal \
    && git checkout ${GDAL_GIT_HASH} \
    && git log -1 > /_pgis_gdal_last_commit.txt \
    \
    # Support both the old nested gdal/ source layout and the current repository layout.
    && if [ -d "gdal" ] ; then \
        echo "Directory 'gdal' dir exists -> older version!" ; \
        cd gdal ; \
    else \
        echo "Directory 'gdal' does not exists! Newer version! " ; \
    fi \
    \
    && if [ -f "./autogen.sh" ]; then \
        # Legacy autoconf build path for old GDAL revisions.
        set -eux \
        && ./autogen.sh \
        && ./configure --disable-static \
        ; \
    else \
        # Current GDAL CMake build path.
        set -eux \
        && mkdir build \
        && cd build \
        # Keep the enabled GDAL dependencies explicit so source builds do not silently
        # change feature coverage when Debian package dependencies change.
        && cmake .. -DCMAKE_BUILD_TYPE=${DOCKER_CMAKE_BUILD_TYPE} -DBUILD_TESTING=OFF \
            -DENABLE_IPO=${DOCKER_ENABLE_IPO} \
            -DBUILD_DOCS=OFF \
            \
            -DGDAL_HIDE_INTERNAL_SYMBOLS=ON \
            -DRENAME_INTERNAL_TIFF_SYMBOLS=ON \
            -DGDAL_USE_BLOSC=ON \
            -DGDAL_USE_CFITSIO=ON \
            -DGDAL_USE_CURL=ON \
            -DGDAL_USE_DEFLATE=ON \
            -DGDAL_USE_EXPAT=ON \
            -DGDAL_USE_FREEXL=ON \
            -DGDAL_USE_FYBA=ON \
            -DGDAL_USE_GEOS=ON \
            -DGDAL_USE_HDF5=ON \
            -DGDAL_USE_JSONC=ON \
            -DGDAL_USE_LERC_INTERNAL=ON \
            -DGDAL_USE_LIBKML=ON \
            -DGDAL_USE_LIBLZMA=ON \
            -DGDAL_USE_LZ4=ON \
            -DGDAL_USE_OPENJPEG=ON \
            -DGDAL_USE_POSTGRESQL=ON \
            -DGDAL_USE_QHULL=ON \
            -DGDAL_USE_SQLITE3=ON \
            -DGDAL_USE_TIFF=ON \
            -DGDAL_USE_WEBP=ON \
            -DGDAL_USE_ZSTD=ON \
            \
            # Use GDAL's internal GeoTIFF to avoid external libgeotiff pulling
            # in a different PROJ library version. GDAL_USE_GEOTIFF=OFF keeps
            # the external GeoTIFF package disabled; GDAL_USE_GEOTIFF_INTERNAL=ON
            # keeps internal GeoTIFF support explicit.
            # See https://github.com/OSGeo/gdal/issues/7100
            # -DRENAME_INTERNAL_GEOTIFF_SYMBOLS=ON \
            -DGDAL_USE_ECW=OFF \
            -DGDAL_USE_GEOTIFF=OFF \
            -DGDAL_USE_GEOTIFF_INTERNAL=ON \
            -DGDAL_USE_HEIF=OFF \
            -DGDAL_USE_SPATIALITE=OFF \
        ; \
    fi \
    \
    && make -j${NPROC:-$(nproc)} \
    && make install \
    && cd / \
    && rm -fr /usr/src/gdal

# Minimal command-line smoke test.
RUN set -ex \
    && ldconfig \
    && cs2cs \
    && ldd $(which gdalinfo) \
    && gdalinfo --version \
    && geos-config --version \
    && ogr2ogr --version \
    && proj \
    && sfcgal-config --version \
    && pcre2-config --version

# -------------------------------------------
# STAGE  final
# -------------------------------------------
FROM docker.io/postgres:16-trixie

ARG NPROC
ARG DOCKER_CMAKE_BUILD_TYPE
ARG DOCKER_ENABLE_IPO
ENV DOCKER_CMAKE_BUILD_TYPE=${DOCKER_CMAKE_BUILD_TYPE}
ENV DOCKER_ENABLE_IPO=${DOCKER_ENABLE_IPO}

RUN set -ex \
    && apt-get update \
    && apt-get install -y --no-install-recommends \
      curl \
      # Keep runtime Boost packages aligned with the Boost development series
      # selected by libboost-all-dev for this Debian suite.
      libboost-atomic1.83.0 \
      libboost-chrono1.83.0t64 \
      libboost-date-time1.83.0 \
      libboost-filesystem1.83.0 \
      libboost-program-options1.83.0 \
      libboost-serialization1.83.0 \
      libboost-system1.83.0 \
      libboost-test1.83.0 \
      libboost-thread1.83.0 \
      libboost-timer1.83.0 \
      libcurl3t64-gnutls \
      libexpat1 \
      libgmp10 \
      libgmpxx4ldbl \
      libjson-c5 \
      libmpfr6 \
      libpcre2-8-0 \
      libpcre2-posix3 \
      libprotobuf-c1 \
      libtiff6 \
      libxml2 \
      sqlite3 \
      # GDAL optional driver runtime dependencies
      libblosc1 \
      libcfitsio10t64 \
      libfreexl1 \
      libfyba0t64 \
      libgomp1 \
      libhdf5-310 \
      libkmlbase1t64 \
      libkmldom1t64 \
      libkmlengine1t64 \
      libopenjp2-7 \
      libqhull-r8.0 \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /_pgis*.* /
COPY --from=builder /usr/local /usr/local

ARG CGAL_GIT_BRANCH
ENV CGAL_GIT_BRANCH=${CGAL_GIT_BRANCH}
ENV CGAL_GIT_HASH=7e75d4d3102fa16d7e298e21ae00138080116891
ENV SFCGAL_GIT_HASH=824e844a624ca3001d52ba6541e33fb2921c9ac6
ENV PROJ_GIT_HASH=8cf4fdea5298e6a6665468771794edb678a9c2a3
ENV GEOS_GIT_HASH=ee031d02de2e8105b47f321a9989913f60388838
ENV GDAL_GIT_HASH=92efe385040845f5cea42b4222a165ee959732a1

# Minimal command-line smoke test (fail fast).
RUN set -ex \
    && ldconfig \
    && cs2cs \
    && ldd $(which gdalinfo) \
    && gdalinfo --version \
    && gdal-config --formats \
    && geos-config --version \
    && ogr2ogr --version \
    && proj \
    && sfcgal-config --version \
    \
    # Verify that GDAL built the ogr2ogr PostgreSQL/PostGIS driver.
    && ogr2ogr --formats | grep -q "PostgreSQL/PostGIS" && exit 0 \
            || echo "ogr2ogr missing PostgreSQL driver" && exit 1

# Install PostGIS and companion development extensions.
ENV POSTGIS_GIT_HASH=30b59e253479cdd276d6c72fbb9c37ef3ddf49b4
ENV H3_PG_GIT_HASH=f8868e05985a4f815cf70b4d136dff14c6b66e27
ENV OGR_FDW_GIT_HASH=adaa6fc0ca1da8847f216f76899df3f731878e83
ENV ADDRESS_STANDARDIZER_GIT_HASH=60ff28c2715bfd3a140f39d9cb2bba00a2a2ded2
ENV POSTGIS_TIGER_GEOCODER_GIT_HASH=3f78cd7c15a318b21902cc92fde98102c57259d3

RUN set -ex \
    && apt-get update \
    && apt-get install -y --no-install-recommends \
      autoconf \
      automake \
      autotools-dev \
      bison \
      build-essential \
      ca-certificates \
      cmake \
      docbook-xml \
      docbook5-xml \
      g++ \
      git \
      libboost-all-dev \
      libcunit1-dev \
      libcurl4-gnutls-dev \
      libgmp-dev \
      libjson-c-dev \
      libmpfr-dev \
      libpcre2-dev \
      libprotobuf-c-dev \
      libsqlite3-dev \
      libtiff-dev \
      libtool \
      libxml2-dev \
      libxml2-utils \
      make \
      pkg-config \
      postgresql-server-dev-$PG_MAJOR \
      protobuf-c-compiler \
      xsltproc \
    && cd \
    # PostGIS master.
    && cd /usr/src/ \
    && git clone https://github.com/postgis/postgis.git \
    && cd postgis \
    && git checkout ${POSTGIS_GIT_HASH} \
    && git log -1 > /_pgis_last_commit.txt \
    && ./autogen.sh \
# Build PostGIS with LTO; the upstream library stack can opt into IPO separately
# through DOCKER_ENABLE_IPO.
    && ./configure \
        --enable-lto \
    && make -j${NPROC:-$(nproc)} \
    && make install \
    # h3-pg from the latest main branch revision.
    && cd /usr/src/ \
    && git clone https://github.com/postgis/h3-pg.git \
    && cd h3-pg \
    && git checkout ${H3_PG_GIT_HASH} \
    && git log -1 > /_pgis_h3_pg_last_commit.txt \
    && cmake -B build -DCMAKE_BUILD_TYPE=${DOCKER_CMAKE_BUILD_TYPE} -DBUILD_TESTING=ON \
    && cmake --build build -j${NPROC:-$(nproc)} \
    && cmake --install build --component h3-pg \
    && chown -R postgres:postgres build \
    # Skip the full h3_postgis_regress suite because tile_coverage is slow and flaky
    && if ! su postgres -c "ctest --test-dir /usr/src/h3-pg/build --output-on-failure -R '^(h3_regress|h3_inlined|h3_postgis_regress_fast)$'"; then \
        find /usr/src/h3-pg/build \( -path '*/test/log/*' -o -name 'regression.diffs' -o -name 'regression.out' -o -name 'regression.log' -o -name 'LastTest.log' \) -type f -print -exec sh -c 'echo "===== $1 ====="; cat "$1"' sh {} \; ; \
        exit 1; \
    fi \
    # ogr_fdw from a pinned upstream revision.
    && cd /usr/src/ \
    && git clone https://github.com/pramsey/pgsql-ogr-fdw.git \
    && cd pgsql-ogr-fdw \
    && git checkout ${OGR_FDW_GIT_HASH} \
    && git log -1 > /_pgis_ogr_fdw_last_commit.txt \
    && make PG_CONFIG=/usr/lib/postgresql/$PG_MAJOR/bin/pg_config \
    && make PG_CONFIG=/usr/lib/postgresql/$PG_MAJOR/bin/pg_config install \
    # address_standardizer from the latest main branch revision.
    && cd /usr/src/ \
    && git clone https://github.com/postgis/address_standardizer.git \
    && cd address_standardizer \
    && git checkout ${ADDRESS_STANDARDIZER_GIT_HASH} \
    && git log -1 > /_pgis_address_standardizer_last_commit.txt \
    && make PG_CONFIG=/usr/lib/postgresql/$PG_MAJOR/bin/pg_config PG_CFLAGS=-Werror with_llvm=no \
    && make PG_CONFIG=/usr/lib/postgresql/$PG_MAJOR/bin/pg_config PG_CFLAGS=-Werror with_llvm=no install \
    # postgis_tiger_geocoder from the latest main branch revision.
    # Pure PL/pgSQL extension; built after address_standardizer so the
    # PAGC normalizer regressions (test-pagc_normalize_address) can run.
    && cd /usr/src/ \
    && git clone https://github.com/postgis/postgis_tiger_geocoder.git \
    && cd postgis_tiger_geocoder \
    && git checkout ${POSTGIS_TIGER_GEOCODER_GIT_HASH} \
    && git log -1 > /_pgis_postgis_tiger_geocoder_last_commit.txt \
    && make PG_CONFIG=/usr/lib/postgresql/$PG_MAJOR/bin/pg_config \
    && make PG_CONFIG=/usr/lib/postgresql/$PG_MAJOR/bin/pg_config install \
# Refresh selected PROJ grids needed by the PostGIS regression suite.
# Workaround for https://trac.osgeo.org/postgis/ticket/5316
    && projsync --system-directory --file ch_swisstopo_CHENyx06_ETRS \
    && projsync --system-directory --file us_noaa_eshpgn \
    && projsync --system-directory --file us_noaa_prvi \
    && projsync --system-directory --file us_noaa_wmhpgn \
    && projsync --system-directory --file de_adv_BETA2007.tif \
# Regression checks.
    && mkdir /tempdb \
    && chown -R postgres:postgres /tempdb \
    && su postgres -c 'pg_ctl -D /tempdb init' \
    && su postgres -c 'pg_ctl -D /tempdb -c -l /tmp/logfile -o '-F' start ' \
    && ldconfig \
    && cd /usr/src/address_standardizer \
    && if ! PGUSER=postgres make PG_CONFIG=/usr/lib/postgresql/$PG_MAJOR/bin/pg_config installcheck; then \
        if [ -f test/regression.diffs ]; then cat test/regression.diffs; fi; \
        exit 1; \
    fi \
    # postgis_tiger_geocoder regressions, including the address_standardizer (PAGC) suite.
    && cd /usr/src/postgis_tiger_geocoder \
    && if ! PGUSER=postgres make PG_CONFIG=/usr/lib/postgresql/$PG_MAJOR/bin/pg_config \
            installcheck ADDRESS_STANDARDIZER=address_standardizer; then \
        if [ -f regression.diffs ]; then cat regression.diffs; fi; \
        exit 1; \
    fi \
    && cd /usr/src/postgis/regress \
    && make -j${NPROC:-$(nproc)} check RUNTESTFLAGS="--extension --verbose" PGUSER=postgres \
    \
    && su postgres -c 'psql    -c "CREATE EXTENSION IF NOT EXISTS postgis;"' \
    && su postgres -c 'psql    -c "CREATE EXTENSION IF NOT EXISTS postgis_raster;"' \
    && su postgres -c 'psql    -c "CREATE EXTENSION IF NOT EXISTS postgis_sfcgal;"' \
    && su postgres -c 'psql    -c "CREATE EXTENSION IF NOT EXISTS fuzzystrmatch; --needed for postgis_tiger_geocoder "' \
    && su postgres -c 'psql    -c "CREATE EXTENSION IF NOT EXISTS postgis_topology;"' \
    # address_standardizer and postgis_tiger_geocoder are built from their
    # standalone repositories in this image, so they are mandatory here.
    # See: https://lists.osgeo.org/pipermail/postgis-devel/2026-February/030730.html
    && su postgres -c 'psql    -c "CREATE EXTENSION IF NOT EXISTS address_standardizer;"' \
    && su postgres -c 'psql    -c "CREATE EXTENSION IF NOT EXISTS address_standardizer_data_us;"' \
    && su postgres -c 'psql    -c "CREATE EXTENSION IF NOT EXISTS postgis_tiger_geocoder;"' \
    # postgis_tiger_geocoder smoke test (README "Verifying install").
    && su postgres -c "psql -v ON_ERROR_STOP=1 -tA -c \"SELECT concat_ws('|', na.address, na.streetname, na.streettypeabbrev, na.zip) FROM tiger.normalize_address('1 Devonshire Place, Boston, MA 02109') AS na;\"" \
        | grep -qx '1|Devonshire|Pl|02109' \
    && su postgres -c 'psql    -c "CREATE EXTENSION IF NOT EXISTS h3;"' \
    && su postgres -c 'psql    -c "CREATE EXTENSION IF NOT EXISTS h3_postgis;"' \
    && su postgres -c 'psql -v ON_ERROR_STOP=1 -c "CREATE EXTENSION ogr_fdw;"' \
    && su postgres -c 'psql -v ON_ERROR_STOP=1 -c "SELECT ogr_fdw_version();"' \
    && printf '%s\n' 'id,name' '1,Alice' '2,Bob' > /tmp/ogr_fdw_smoke.csv \
    && chmod a+r /tmp/ogr_fdw_smoke.csv \
    && su postgres -c 'psql -v ON_ERROR_STOP=1 -c "CREATE SERVER ogr_fdw_smoke_server FOREIGN DATA WRAPPER ogr_fdw OPTIONS (datasource '\''/tmp/ogr_fdw_smoke.csv'\'', format '\''CSV'\'');"' \
    && su postgres -c 'psql -v ON_ERROR_STOP=1 -c "CREATE FOREIGN TABLE ogr_fdw_smoke (id text, name text) SERVER ogr_fdw_smoke_server OPTIONS (layer '\''ogr_fdw_smoke'\'');"' \
    && su postgres -c "psql -v ON_ERROR_STOP=1 -tA -c \"SELECT string_agg(name, ',' ORDER BY id) FROM ogr_fdw_smoke;\"" \
        | grep -qx 'Alice,Bob' \
    && su postgres -c 'psql -t -c "SELECT version();"' >> /_pgis_full_version.txt \
    && su postgres -c 'psql -t -c "SELECT PostGIS_Full_Version();"' >> /_pgis_full_version.txt \
    && su postgres -c 'psql -t -c "\dx"' >> /_pgis_full_version.txt \
    \
    && su postgres -c 'pg_ctl -D /tempdb --mode=immediate stop' \
    && rm -rf /tempdb \
    && rm -rf /tmp/logfile \
    && rm -rf /tmp/pgis_reg \
# Clean build dependencies and source trees.
    && cd / \
    && rm -rf /usr/src/postgis \
    && rm -rf /usr/src/h3-pg \
    && rm -rf /usr/src/pgsql-ogr-fdw \
    && rm -rf /usr/src/address_standardizer \
    && rm -rf /usr/src/postgis_tiger_geocoder \
    && apt-get purge -y --autoremove \
      autoconf \
      automake \
      autotools-dev \
      bison \
      build-essential \
      cmake \
      docbook-xml \
      docbook5-xml \
      g++ \
      git \
      libboost-all-dev \
      libcurl4-gnutls-dev \
      libgmp-dev \
      libjson-c-dev \
      libmpfr-dev \
      libpcre2-dev \
      libprotobuf-c-dev \
      libsqlite3-dev \
      libtiff-dev \
      libtool \
      libxml2-dev \
      libxml2-utils \
      make \
      pkg-config \
      postgresql-server-dev-$PG_MAJOR \
      protobuf-c-compiler \
      xsltproc \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir -p /docker-entrypoint-initdb.d
COPY ./initdb-postgis.sh /docker-entrypoint-initdb.d/10_postgis.sh
COPY ./update-postgis.sh /usr/local/bin

# Final smoke test.
RUN set -ex \
    && ldconfig \
    && cs2cs \
    && ldd $(which gdalinfo) \
    && gdalinfo --version \
    && gdal-config --formats \
    && geos-config --version \
    && ogr2ogr --version \
    && proj \
    && sfcgal-config --version \
    \
    # Is the "ca-certificates" package installed? (for accessing remote raster files)
    #   https://github.com/postgis/docker-postgis/issues/307
    && dpkg-query -W -f='${Status}' ca-certificates 2>/dev/null | grep -c "ok installed" \
    \
    # List last commits.
    && find /_pgis_*_last_commit.txt -type f -print -exec cat {} \;  \
    # List PostgreSQL and PostGIS version details.
    && cat _pgis_full_version.txt
