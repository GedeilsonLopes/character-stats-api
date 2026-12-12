# Character Stats API

A small ASP.NET Core Minimal API for managing RPG-style characters and resolving attacks between them. Built as a hands-on C#/.NET portfolio project, with a separate domain layer and automated tests.

## Tech stack

- C# / .NET 10
- ASP.NET Core Minimal APIs
- Swagger / OpenAPI (Swashbuckle)
- xUnit tests

## Project structure

```
src/
  CharacterStats/        Domain model and combat rules (Character, CharacterStatsService)
  CharacterStats.Api/    HTTP layer: Minimal API endpoints and request/response contracts
tests/
  CharacterStats.Test/   Unit and API tests
```

## Endpoints

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/characters` | List all characters |
| `GET` | `/characters/{id}` | Get a character by id |
| `POST` | `/characters/create` | Create a character (`name`, `maxHealth`, `attackPower`, `defensePower`) |
| `POST` | `/characters/{attackerId}/attack` | Attack another character (`defenderId` in the body); returns damage dealt, remaining health and whether the defender is alive |

Domain rules are validated in the model (name required, positive health/attack, non-negative defense), health is clamped between 0 and max health, and attacking with or against a dead character returns `409 Conflict`.

> Note: characters are currently stored in memory, so data resets when the API restarts. Persistence is a planned next step.

## Running locally

Requires the .NET 10 SDK.

```bash
dotnet run --project src/CharacterStats.Api
```

Then open the Swagger UI at `http://localhost:5000/swagger` (or the URL printed in the console) to explore and try the endpoints.

## Running the tests

```bash
dotnet test
```

## Author

Gedeilson Lopes — Mendix developer (since 2021) building C#/.NET skills.
[LinkedIn](https://www.linkedin.com/in/gedeilson-lopes/)
