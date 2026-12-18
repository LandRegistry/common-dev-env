FROM floci/floci:2.3.0-compat@sha256:ecfd33bb98d3e0ce0e11d528730f0827c08ab18c9b331865203d67ec65c10c07

ENV AWS_ENDPOINT_URL=http://floci:4566 \
    AWS_DEFAULT_REGION=us-east-1 \
    AWS_ACCESS_KEY_ID=super \
    AWS_SECRET_ACCESS_KEY=secretkey \
    FLOCI_STORAGE_SERVICES_S3_MODE=persistent \
    FLOCI_STORAGE_PERSISTENT_PATH=/app/data

# The web console is provisioned separately from the main floci service, so it's disabled here to avoid confusion.
ENV FLOCI_SERVICES_UI_ENABLED=false
