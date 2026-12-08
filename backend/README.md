# Backend

The learning platform's REST API, built with Node.js, Express, and TypeScript.

## Environment variables

Copy `.env.example` to `.env`.

Adjust the values as needed.

```
  cp .env.example .env
```

## Docker

Start the Docker containers in the background.

```
docker compose up -d
```

Stop the Docker containers.

```
docker compose stop
```

## Install dependencies

```
yarn
```

## Run locally

```
yarn dev
```

## Build and run

```
yarn build
yarn start
```

## Run tests

```
yarn test
```
