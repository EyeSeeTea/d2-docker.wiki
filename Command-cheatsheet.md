# Command cheatsheet

## Image name description

```
docker.eyeseetea.com/widp/dhis2-data:2.34-WIDP-DEV
```

- Registry: ``docker.eyeseetea.com``
- Project: ``widp``
- Image: ``dhis2-data``
- Version: ``2.34-WIDP-DEV``

## Starting dockers

### Start a docker (with logs)

```
d2-docker start docker.eyeseetea.com/widp/dhis2-data:2.34-WIDP-DEV
```

Wait until ``DHIS2 instance ready`` message appears on the logs for instance to boot up on port ``8080``.

To stop the instance, press ``Control + C``.

### Start a docker in the background

```
d2-docker start docker.eyeseetea.com/widp/dhis2-data:2.34-WIDP-DEV -d
```

To stop the instance:

```
d2-docker stop docker.eyeseetea.com/widp/dhis2-data:2.34-WIDP-DEV
```

### Start a docker keeping data

```
d2-docker start docker.eyeseetea.com/widp/dhis2-data:2.34-WIDP-DEV -k
```

### Start a docker fresh with the latest version online

```
d2-docker start docker.eyeseetea.com/widp/dhis2-data:2.34-WIDP-DEV --pull
```

### Save locally your changes (avoids data loss)

```
d2-docker commit docker.eyeseetea.com/widp/dhis2-data:2.34-WIDP-DEV
```

### Make a personal copy of the docker

```
d2-docker copy docker.eyeseetea.com/widp/dhis2-data:2.34-WIDP-DEV docker.eyeseetea.com/widp/dhis2-data:2.34-copy-name
```