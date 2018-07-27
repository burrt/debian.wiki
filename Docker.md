## Basics

```
docker ps  # show running

# get IP address of container
docker inspect -f "{{ .NetworkSettings.IPAddress }}" <containerNameOrId>
```

## Postgres

Refer to [the docs](#https://docs.docker.com/samples/library/postgres/#start-a-postgres-instance) for the complete details. [Here is also another link that might be useful](#https://medium.com/@lvthillo/connect-from-local-machine-to-postgresql-docker-container-f785f00461a7).

```
docker run --name some-postgres -e POSTGRES_PASSWORD=mysecretpassword -d postgres

# linking it to your app
docker run --name some-app --link some-postgres:postgres -d application-that-uses-postgres
```