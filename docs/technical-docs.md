# Technical Documentation

## Running the application
### Installation
This application is built around docker and docker-compose. Thus you will require to have docker installed on your machine. You can find the installation instructions for docker [here](https://docs.docker.com/get-docker/). Then install docker compose by following the instructions [here](https://docs.docker.com/compose/install/).

With docker installed run the following
```bash
docker-compose up
```
This will start the application and you can access it on `http://localhost:3000`

Furthermore, in case you want to run only the backend or frontend you can run the following commands
```bash
docker-compose up flask-api

docker-compose up nextjs-app
```

## Technical Overview
## API Documentation

- [Contributing Guide](contributing)

The api spec is currently WIP...
