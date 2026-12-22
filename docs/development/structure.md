# Navigate the project structure

The code follows an Action–Domain–Responder (ADR) style. It is organised by layer, then by responsibility.

## Layers

| Layer | Responsibility |
| --- | --- |
| **Application** | Handles HTTP requests and coordinates use cases |
| **Domain** | Holds the business models and the contracts they need |
| **Infrastructure** | Implements the domain contracts with external systems, such as a database |

The domain does not depend on the other two layers. It defines repository interfaces, and the infrastructure layer implements them. This lets tests replace the database with in-memory repositories.

## How a request flows

```mermaid
flowchart LR
    Request([Request]) --> Index[public/index.php]
    Index --> Middleware
    Middleware --> Action
    Action -->|input DTO| Service
    Service --> Interface[Repository interface]
    Interface -. implemented by .-> Repository[Eloquent repository]
    Repository --> Database[(Database)]
```

1. `public/index.php` creates the application and passes it the request.
2. The router matches the request to an action.
3. The action builds an input DTO, where the use case needs one, and calls a service.
4. The service applies the application logic. It reads and writes data through a repository interface.
5. The action converts the result to an output DTO, where there is one, and returns the response.

A DTO (data transfer object) carries data into or out of a use case.

## Directories

```plaintext
├── app/                         # Application code, autoloaded as App\
│   ├── Application/
│   │   ├── Actions/             # HTTP actions, one per endpoint
│   │   ├── DTOs/
│   │   │   ├── Inputs/          # Validated use-case input
│   │   │   └── Outputs/         # Serialisable response output
│   │   ├── Exceptions/          # Application-specific exceptions
│   │   ├── Middleware/          # HTTP middleware
│   │   ├── Services/            # Application logic
│   │   └── ApiDefinition.php    # Title, version and server of the OpenAPI document
│   ├── Domain/
│   │   ├── Exceptions/          # Domain exceptions
│   │   ├── Models/              # Domain models
│   │   └── Repositories/        # Repository interfaces
│   ├── Infrastructure/
│   │   └── Persistence/
│   │       ├── Models/          # Eloquent models
│   │       └── Repositories/    # Repository implementations
│   └── helpers.php              # Global helper functions
├── bootstrap/                   # Application setup
├── database/
│   ├── migrations/              # Phinx migrations
│   └── seeds/                   # Phinx seeders
├── public/                      # Web server document root
│   └── index.php                # HTTP entry point
├── resources/
│   ├── http/                    # Example HTTP requests
│   └── openapi/                 # Generated OpenAPI document, not committed
├── storage/
│   └── logs/                    # Application logs, not committed
├── tests/
│   ├── Integration/             # Tests through the HTTP stack and database
│   ├── Support/                 # Factories, fixtures and in-memory repositories
│   └── Unit/                    # Isolated tests
└── workbench/                   # Local packages and experiments, not committed
```

For what each `bootstrap/` file does, see [Configure the application](./configuration.md#bootstrap-files).

## Where to put new code

| To add | Put it in |
| --- | --- |
| An endpoint | An action in `app/Application/Actions/`, and a route in `bootstrap/routes.php` |
| Application logic | A service in `app/Application/Services/` |
| A business model | `app/Domain/Models/` |
| Data access | An interface in `app/Domain/Repositories/`, an implementation in `app/Infrastructure/Persistence/Repositories/`, and a [binding](./configuration.md#bind-an-interface) |
| A database table | A migration in `database/migrations/` |

Folders group code by responsibility, not by feature. If the project grows large, group by feature inside each layer.
