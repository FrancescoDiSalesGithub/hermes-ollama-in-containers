# hermes-ollama-in-containers
run hermes and ollama using docker containers

# How to run
just launch with the command docker-compose:

```
docker compose up -d
```

# how to connect to hermes

First run:
```
docker exec -it hermes /bin/bash
```

When you are in the hermes container run:
```
hermes model
```

a guided setup will start and it will let you configure your hermes agent, after the wizard configuration, run the command:
```
hermes
```
When starting your agent tell it  to save the data in: 
```
/opt/data/userdata

```
