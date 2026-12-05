# ── Stage 1: chef (dependency layer cache) ────────────────────────────────────
FROM rust:1-slim-bookworm AS chef
# webauthn-rs pulls in openssl-sys, which needs the OpenSSL headers + pkg-config
# to build (the rest of the stack is rustls). Install them here so the shared
# chef base covers both `cargo chef cook` and the real build.
RUN apt-get update && apt-get install -y --no-install-recommends \
        pkg-config \
        libssl-dev \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
# The compiler version comes from rust-toolchain.toml, not the image tag (the
# `rust:1` image only supplies rustup). Install it here, before anything
# compiles: the builder stage runs `cargo chef cook` before `COPY . .`, so the
# file has to be present in this shared base for every stage to use the pin.
COPY rust-toolchain.toml .
RUN rustup toolchain install && rustc --version
RUN cargo install cargo-chef --locked

# ── Stage 2: planner ──────────────────────────────────────────────────────────
FROM chef AS planner
COPY . .
RUN cargo chef prepare --recipe-path recipe.json

# ── Stage 3: builder ──────────────────────────────────────────────────────────
FROM chef AS builder
COPY --from=planner /app/recipe.json recipe.json
# Build only deps first (cached unless Cargo.toml changes)
RUN cargo chef cook --release --recipe-path recipe.json

COPY . .
# We use sqlx's runtime (builder) API throughout — no query! macros — so no
# live database is needed at compile time.
RUN cargo build --release --bin whots-server

# ── Stage 4: runtime ──────────────────────────────────────────────────────────
FROM debian:bookworm-slim AS runtime
RUN apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        libssl3 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY --from=builder /app/target/release/whots-server /usr/local/bin/whots-server

EXPOSE 3001
CMD ["whots-server"]
