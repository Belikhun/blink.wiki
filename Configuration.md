# ⚙️ Configuration

Configuration is a class of static properties. `config.define.php` declares it, `config.php` sets the values, and both live in the project root:

```php
// config.define.php
class CONFIG extends CoreConfig {
	// Settings of your own belong here.
	public static string $BILLING_ENDPOINT = "https://billing.example.com";
}
```

```php
// config.php
CONFIG::$APP_NAME = "My Site";
CONFIG::$DEBUG = false;
CONFIG::$DB_DRIVER = "MySQLi";
CONFIG::$BILLING_ENDPOINT = env("BILLING_ENDPOINT", CONFIG::$BILLING_ENDPOINT);
```

Keep secrets out of `config.php` and read them from the environment with `env()`. `config.php` is in the default `.gitignore` for that reason; commit `config.define.php` instead.


# Application

| Setting | Default | Meaning |
|----|----|----|
| `$APP_NAME` | `"My Web App"` | Shown wherever the site names itself |
| `$APP_VERSION` | `"1.0.0"` | The application's version; part of the cache version |
| `$BLINK_VERSION` | | Blink's own version. Read it, don't set it. |
| `$ENV` | `"default"` | Which `.env` file `Environment::load()` reads |
| `$DEBUG` | `true` | Error pages carry the stack trace and context. Off in production. |
| `$MODULES` | `[]` | The application's modules, in boot order |
| `$TIMEZONE` | `"UTC"` | The timezone PHP runs in |
| `$LANG` | `"en"` | The default language |
| `$LANGS` | | Directories holding language files |
| `$W_MODE` | `true` | The sticker on the error page |


# Paths

| Setting | Default |
|----|----|
| `$ROUTES_ROOT` | `BASE_PATH . "/routes"` |
| `$TEMPLATES_ROOT` | `BASE_PATH . "/templates"` |
| `$FILES_ROOT` | `DATA_ROOT . "/files"` |
| `$CACHE_ROOT` | `DATA_ROOT . "/caches"` |
| `$ERRORS_ROOT` | `DATA_ROOT . "/errors"` |
| `$AUTOLOAD` | `[ "App\\" => BASE_PATH . "/classes" ]` |
| `$INCLUDES` | `[ BASE_PATH . "/includes", BASE_PATH . "/classes" ]` |

`$AUTOLOAD` maps namespace prefixes to directories; `$INCLUDES` are the directories the scan falls back to. See [Autoload](Autoload).


# Database

| Setting | Default | Meaning |
|----|----|----|
| `$DB_DRIVER` | `"MySQLi"` | `MySQLi` or `SQLite3` |
| `$DB_HOST` | `"127.0.0.1"` | MySQL host |
| `$DB_PORT` | `0` | MySQL port; 0 uses PHP's default |
| `$DB_USER`, `$DB_PASS`, `$DB_NAME` | `""` | MySQL credentials |
| `$DB_PATH` | `BASE_PATH . "/db"` | Where SQLite keeps its file |


# Files

| Setting | Default | Meaning |
|----|----|----|
| `$FILE_STORE` | `FILE_STORE_FS` | Where uploads live |
| `$FILE_PERMISSIONS` | `0644` | Mode for files blink writes |
| `$IMAGE_ALLOW` | png, jpg, webp, gif, tif, jpeg, bmp | Accepted image extensions |
| `$IMAGE_SIZE` | `6291456` | Largest accepted image, in bytes |


# Sessions

| Setting | Default |
|----|----|
| `$SESSION_LIFETIME` | `86400` |
| `$TOKEN_LIFETIME` | `86400` |
| `$REVERSE_PROXY` | `false` |

Turn `$REVERSE_PROXY` on only behind a proxy you control: it makes blink trust `X-Forwarded-For` for the client address, which anyone can otherwise send.


# Terra

| Setting | Default | Meaning |
|----|----|----|
| `$TERRA_AUTO_APPLY` | `true` | Raise pending layers during web requests |
| `$TERRA_WAIT` | `10` | Seconds a request waits for another process's apply |
| `$TERRA_PATHS` | `[]` | Extra layer directories |

See [Terra](Terra). Several hosts sharing one database should turn auto-apply off and run `terra:apply` at deploy time.


# Ticker

| Setting | Default | Meaning |
|----|----|----|
| `$TICKER_STORE` | `"database"` | `database`, or `direct` to run tasks inline |
| `$TICKER_QUEUE` | `"default"` | The queue a task goes to when it names none |
| `$TICKER_RETRY_AFTER` | `90` | Seconds before a claimed task can be claimed again |

See [Ticker](Ticker).


# Lightrail

| Setting | Default | Meaning |
|----|----|----|
| `$LIGHTRAIL_QUEUE` | `"lightrail"` | Where background and batched handlers go |
| `$LIGHTRAIL_TRAIL` | `true` | Record a dispatch and handler trail for every event |

Turning the trail off also rejects the background and batched execution modes, which both resume from a stored dispatch row. See [Lightrail](Lightrail).


# Trace

| Setting | Default | Meaning |
|----|----|----|
| `$TRACE_RETENTION_DAYS` | `365` | Days an audit entry is kept. `0` keeps everything. |
| `$TRACE_PURGE_BATCH` | `5000` | Rows deleted per statement by `trace:purge` |

See [Trace](Trace).


# Lock and console

| Setting | Default | Meaning |
|----|----|----|
| `$LOCK_STORE` | `"database"` | `database` or `file` |
| `$CLI_MEMORY_LIMIT` | `"512M"` | Applied to console commands when the current limit is lower |


# Constants

Defined by `setup.php` before configuration is read:

| Constant | Is |
|----|----|
| `BASE_PATH` | The project root |
| `CORE_ROOT` | Where blink itself lives |
| `APP_ROOT` | The application root; the same as `BASE_PATH` |
| `DATA_ROOT` | `BASE_PATH . "/data"` |
| `VENDOR_ROOT` | `BASE_PATH . "/vendor"` |
| `BLINK_IS_CLI` | Whether this is a console run |


# The environment

Blink reads the process environment, then an env file in the project root on top of it. `CONFIG::$ENV` names the file: `default` reads `.env`, anything else reads `{name}.env`, so a staging box can carry a `staging.env` beside the usual one.

```
DB_PASS=secret
BILLING_ENDPOINT=https://billing.example.com
```

```php
env("DB_PASS");
env("PORT", 8080, TYPE_INT);
```

Values are shown on the error page's **Environments** context when debugging is on, so keep production secrets out of a debugging site.
