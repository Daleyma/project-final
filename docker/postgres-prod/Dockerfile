# Base image
FROM postgres:latest

# Variables de entorno por defecto
ENV POSTGRES_USER=jira
ENV POSTGRES_PASSWORD=JiraRush
ENV POSTGRES_DB=jira
ENV PGDATA=/var/lib/postgresql/data/pgdata

# Exponer puerto
EXPOSE 5432

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD pg_isready -U $POSTGRES_USER -d $POSTGRES_DB
