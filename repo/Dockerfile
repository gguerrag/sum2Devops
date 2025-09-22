# Simple NGINX site to publish via ACR
FROM nginx:alpine
LABEL org.opencontainers.image.title="Sum2Devops Web Landing"
LABEL org.opencontainers.image.description="NGINX static site for DevOps Experience 2"
LABEL org.opencontainers.image.source="https://dev.azure.com/<ORG>/<PROJECT>/_git/<REPO>"
LABEL org.opencontainers.image.licenses="MIT"
COPY nginx/default.conf /etc/nginx/conf.d/default.conf
COPY src/ /usr/share/nginx/html/
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 CMD wget -qO- http://127.0.0.1:80/ || exit 1
EXPOSE 80
