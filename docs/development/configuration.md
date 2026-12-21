# Configure the application

Configuration values come from environment variables. The files in `bootstrap/` read them and set up the application.

## Environment variables

[`.env.example`](../../.env.example) lists the environment variables and explains them. To create local environment files, follow the [environment setup](../../CONTRIBUTING.md#environment-setup) in the contributing guide.

`APP_ENV` decides which file the application loads. It is read from the process environment, before any file is loaded:

| `APP_ENV` in the process environment | File loaded |
| --- | --- |
| Not set | `.env` |
| `testing` | `.env.test` |
| Any other value | None. Supply every variable through the environment |

- A variable that is already set in the environment takes priority over the same variable in a file.
- PHPUnit sets `APP_ENV` to `testing`.
- The Docker image sets `APP_ENV` to `production`, so it never loads a file.
- Phinx loads its database settings in the same way.

Two optional variables are not in `.env.example`. Both default to `true`:

| Variable | Effect |
| --- | --- |
| `APP_LOG_ERRORS` | Logs errors |
| `APP_LOG_ERROR_DETAILS` | Includes error details in the log |

## Bootstrap files

| File | Purpose |
| --- | --- |
| `app.php` | Creates the Slim application and runs the other files |
| `environment.php` | Loads the environment file |
| `settings.php` | Maps environment variables to named settings, with defaults |
| `dependencies.php` | Registers services in the container, such as the logger and database connection |
| `repositories.php` | Binds domain repository interfaces to their implementations |
| `middleware.php` | Registers application middleware |
| `database.php` | Boots Eloquent once the container is built |
| `routes.php` | Maps HTTP routes to actions |

`app.php` also adds Slim's body parsing, routing and error middleware. `public/index.php` sets up the CORS headers and the handler for fatal errors.

## Add a setting

1. Add the variable to `.env.example`, with a safe placeholder and a comment.
2. Add the variable to your local `.env` and `.env.test`.
3. Map the variable to a setting in `bootstrap/settings.php`:

   ```php
   '<group>' => [
       '<setting>' => get_env('<VARIABLE>', '<default>'),
   ],
   ```

4. Read the setting through `SettingsInterface`, using dot notation:

   ```php
   $settings->get('<group>.<setting>');
   ```

`get_env()` converts `true` and `false` to booleans and returns every other value as a string. Cast numbers yourself. For a comma-separated list, use `get_env_array()`.

## Register a service

The container creates a concrete class automatically when it can resolve the constructor's dependencies. Register a service in `bootstrap/dependencies.php` only when it needs settings or other custom construction:

```php
<Service>::class => static function(ContainerInterface $container) {
    $settings = $container->get(SettingsInterface::class);

    return new <Service>($settings->get('<group>.<setting>'));
},
```

## Bind an interface

Add each repository interface and its implementation to `bootstrap/repositories.php`:

```php
<Repository>Interface::class => static function(): Eloquent<Repository> {
    return new Eloquent<Repository>();
},
```

## Add middleware

To run middleware on every request, add it in `bootstrap/middleware.php`:

```php
$app->add(<Middleware>::class);
```

Slim runs the last middleware added first. Middleware in this file therefore runs before routing and body parsing, so it cannot read the matched route or the parsed body. To run middleware after routing, add it to a route or group in `bootstrap/routes.php`.
