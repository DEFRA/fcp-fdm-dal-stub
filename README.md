![Build](https://github.com/defra/fcp-fdm-dal-stub/actions/workflows/publish.yml/badge.svg)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=DEFRA_fcp-fdm-dal-stub&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=DEFRA_fcp-fdm-dal-stub)
[![Bugs](https://sonarcloud.io/api/project_badges/measure?project=DEFRA_fcp-fdm-dal-stub&metric=bugs)](https://sonarcloud.io/summary/new_code?id=DEFRA_fcp-fdm-dal-stub)
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=DEFRA_fcp-fdm-dal-stub&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=DEFRA_fcp-fdm-dal-stub)
[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=DEFRA_fcp-fdm-dal-stub&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=DEFRA_fcp-fdm-dal-stub)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=DEFRA_fcp-fdm-dal-stub&metric=coverage)](https://sonarcloud.io/summary/new_code?id=DEFRA_fcp-fdm-dal-stub)
[![Dependabot](https://img.shields.io/badge/dependabot-enabled-025E8C?logo=dependabot)](https://github.com/DEFRA/fcp-fdm-dal-stub/blob/main/.github/dependabot.yml)

# Data Access Layer (DAL) stub for Farming Operation Data Store (FODS)

> FODS was previously known as the Farming Data Model (FDM). Repository, service and infrastructure names still use `fdm` for CDP compatibility.

The Farming Operation Data Store (FODS) service is a common component to support data exchange between Farming and Countryside Programme (FCP) services.

FODS subscribes to events across the FCP ecosystem via an AWS SQS queue. These events are persisted and precompiled into a data model which can be queried via REST API endpoints.

The Data Access Layer (DAL) is intended to be the primary consumer of the FODS service. This stub is therefore intended to support development of the FODS service in isolation by simulating the behaviour of the DAL.

## Requirements

### Docker

This application is intended to be run in a Docker container to ensure consistency across environments.

Docker can be installed from [Docker's official website](https://docs.docker.com/get-docker/).

> The test suite includes integration tests which are dependent on a Postgres container so cannot be run without Docker.

## Local development

### Setup

Install application dependencies:

```bash
npm install
```

### Development

To run the application in `development` mode run:

```bash
npm run docker:dev
```

### Code quality checks

After installing the development dependencies, run `npm run check` locally before opening a pull
request. CI runs the same code quality checks.

Run `npm run docker:test` separately to execute the Docker-based test suite.

### Testing

To test the application run:

```bash
npm run docker:test
```

Tests can also be run in watch mode to support Test Driven Development (TDD):

```bash
npm run docker:test:watch
```

### Outbound proxy

In CDP, outbound traffic goes through a proxy using Node.js native proxy support. The following must be set via cdp-app-config, and config validation fails at startup if any are missing when `ENVIRONMENT` is set to anything other than `local`:

| Variable             | Value                                       |
| -------------------- | ------------------------------------------- |
| `NODE_USE_ENV_PROXY` | `1` (Node.js ignores any other value)       |
| `HTTPS_PROXY`        | `http://localhost:3128`                     |
| `NO_PROXY`           | Comma separated hosts that bypass the proxy |

## GraphQL API

The DAL stub exposes a GraphQL API following similar principles to the actual DAL using Apollo Server.

When running locally, Apollo explorer can be used to explore and test the GraphQL API once the application is running. This can be accessed at `http://localhost:3001/graphql`

### Example queries

#### Messages

##### Example 1: Fetching a Message by Correlation ID

```graphql
query Message($correlationId: String!) {
  message(correlationId: $correlationId) {
    correlationId
    created
    crn
    events {
      id
      source
      type
      time
    }
    lastUpdated
    status
  }
}
```

##### Variables

```json
{
  "correlationId": "79389915-7275-457a-b8ca-8bf206b2e67b"
}
```

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query { message(correlationId: \"79389915-7275-457a-b8ca-8bf206b2e67b\") { correlationId created crn events { id source type time } lastUpdated status } }"
  }' \
  http://localhost:3001/graphql
```

##### Example 2: Fetching All Messages with Filters

#### GraphQL Query

```graphql
query GetMessages($filters: MessageFilters) {
  messages(filters: $filters) {
    messages {
      correlationId
      crn
      sbi
      status
      created
      lastUpdated
    }
    links {
      self
      next
      prev
    }
    meta {
      page
      pageSize
    }
  }
}
```

#### Variables

```json
{
  "filters": {
    "crn": 9234567890,
    "sbi": 887654321,
    "page": 1,
    "pageSize": 10
  }
}
```

#### cURL Command

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -H "x-apollo-operation-name: GetMessages" \
  -d '{
    "query": "query GetMessages($filters: MessageFilters) { messages(filters: $filters) { messages { correlationId crn sbi status created lastUpdated } links { self next prev } meta { page pageSize } } }",
    "variables": { "filters": { "crn": 9234567890, "sbi": 887654321, "page": 1, "pageSize": 10 } }
  }' \
  http://localhost:3001/graphql
```

### Example 3: Fetching Paginated Messages

#### GraphQL Query

```graphql
query GetMessages($filters: MessageFilters) {
  messages(filters: $filters) {
    messages {
      correlationId
      crn
      sbi
      status
      created
      lastUpdated
    }
    links {
      self
      next
      prev
    }
    meta {
      page
      pageSize
    }
  }
}
```

#### Variables

```json
{
  "filters": {
    "crn": 9234567890,
    "sbi": 887654321,
    "page": 2,
    "pageSize": 5
  }
}
```

#### cURL Command

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -H "x-apollo-operation-name: GetMessages" \
  -d '{
    "query": "query GetMessages($filters: MessageFilters) { messages(filters: $filters) { messages { correlationId crn sbi status created lastUpdated } links { self next prev } meta { page pageSize } } }",
    "variables": { "filters": { "crn": 9234567890, "sbi": 887654321, "page": 2, "pageSize": 5 } }
  }' \
  http://localhost:3001/graphql
```

## Licence

THIS INFORMATION IS LICENSED UNDER THE CONDITIONS OF THE OPEN GOVERNMENT LICENCE found at:

<http://www.nationalarchives.gov.uk/doc/open-government-licence/version/3>

The following attribution statement MUST be cited in your products and applications when using this information.

> Contains public sector information licensed under the Open Government license v3

### About the licence

The Open Government Licence (OGL) was developed by the Controller of Her Majesty's Stationery Office (HMSO) to enable
information providers in the public sector to license the use and re-use of their information under a common open
licence.

It is designed to encourage use and re-use of information freely and flexibly, with only a few conditions.
