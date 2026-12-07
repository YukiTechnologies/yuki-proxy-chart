# Docker Hub rebuilds nginx:alpine only on nginx releases, so Alpine package fixes reach it late.
# Bump APK_REFRESH (it is also the image tag) to pick up new fixes, then point values.yaml at the new tag.
FROM nginx:1.30.8-alpine
ARG APK_REFRESH=2026-12-07
RUN apk upgrade --no-cache
