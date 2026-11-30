# glossary-api
API for Dictionary of Cancer Terms, Dictionary of Genetics Terms, and other Glossary documents.

## Build and unit tests

Install the .NET 10 SDK (10.0.404 or a newer .NET 10 SDK) and configure
[NuGet access](./integration-tests/README.md#nuget-configuraiton) for the shared packages.
From the repository root, run:

```sh
dotnet restore
dotnet build --configuration Release /WarnAsError
dotnet test --configuration Release
```

Deployment hosts require the .NET 10 ASP.NET Core runtime, or the .NET 10 Hosting Bundle for IIS.

## Acceptance (integration) Tests
Acceptance tests are run using [Karate](https://intuit.github.io/karate/), which is an API testing tool that supports Gherkin tests.

### Prerequities
1. Install Java (at least 8)

### Running Tests
See [Integration Tests Readme](./integration-tests/README.md)
