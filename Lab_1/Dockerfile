FROM postgres:15-bookworm

RUN apt-get update && apt-get install -y --no-install-recommends patroni python3-kazoo python3-psycopg2

COPY postgres0.yml postgres1.yml /

USER postgres
