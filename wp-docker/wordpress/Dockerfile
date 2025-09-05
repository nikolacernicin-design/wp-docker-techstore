FROM wordpress:php8.2-apache
# TCP healthcheck (bez curl/wget)
HEALTHCHECK --interval=10s --timeout=5s --retries=6 \
  CMD bash -c '</dev/tcp/127.0.0.1/80' || exit 1
