# Yily Python SDK — Architecture Proposal

## 1. Objective

Introduce a lightweight, fully typed Python SDK that lets applications retrieve configuration variables from Yily and use them directly in Python code: scripts, web services (FastAPI, Django, Flask), workers and CI jobs.

The SDK follows the [Yily SDK Guidelines — Cross-Language Specification](../sdk-guidelines.md), which is the authoritative reference for this proposal. The existing SDKs are used as behavioral references so the three implementations stay observably identical:

- [`yily-sdk-go`](https://github.com/yannick2009/yily-sdk-go)
- [`yily-sdk-js`](https://github.com/yannick2009/yily-sdk-js)

Where the guidelines and Python conventions could diverge, the guidelines win. Python-specific topics that the guidelines do not settle are isolated in section 14 so they can be discussed, adjusted or dropped without touching the core.

## 2. Scope

The SDK is **read-only**. It supports:

- Connecting to a Yily instance and selecting an environment.
- Authenticating with a pre-provisioned, read-scoped Personal Access Token (PAT).
- Retrieving one variable's active value (`get`).
- Retrieving one variable at a specific version (`get_version`).
- Retrieving every active variable of the environment (`get_all`).
- Loading variables into a typed structure (`load`).
- Batch retrieval through the existing values endpoint.

Out of scope, with no later phase: creating, updating or deleting variables, and any project, environment, tag or token management. PATs are created and managed in the Yily web interface.

## 3. Conformance to the Cross-Language Guidelines

| Guidelines | Requirement | How this proposal satisfies it |
|---|---|---|
| §3 | Single public package named `yily` | `import yily`, one package, private modules prefixed with `_` |
| §3 | Dedicated repository per language | `github.com/yannick2009/yily-sdk-python` |
| §3 | Six identifiable responsibilities | Mapping table in section 4 |
| §4 | `NewClient(config)`, `Load`, `Get`, `GetVersion`, `GetAll` | `Client(config)`, `load`, `get`, `get_version`, `get_all` |
| §4 | Config holds base URL, environment ID, PAT, optional HTTP client, optional timeout (5 s default) | `yily.Config`, section 6 |
| §4 | SDKs must **not** read credentials from environment variables | No `from_env` constructor; the application passes values explicitly |
| §5 | One `POST` batch request; 1–1000 selections; no duplicates | Section 7 |
| §6 | Per-field version selection through mapping metadata | `yily.Var("NAME", version=N)`, section 8 |
| §7 | Convert, then assign only if every conversion succeeds | Section 8.2 |
| §8 | **Standard HTTP client, no additional HTTP dependencies** | `http.client`, section 10 |
| §8 | Configurable timeout (5 s default), cancellation, explicit errors | Sections 6, 9, 10 |
| §8 | Values never logged or persisted | Section 10 |
| §9 | Tests use the language's **standard HTTP test server** | `http.server.ThreadingHTTPServer`, section 11 |
| §10 | Prefer the standard library, avoid dependencies | **Zero runtime dependencies**, section 12 |

Behavioral parity with Go and JS:

| Behavior | Go | JS/TS | Python (proposed) |
|---|---|---|---|
| Active value | `Get(ctx, name)` | `get(name)` | `get(name)` |
| Specific version | `GetVersion(ctx, name, v)` | `getVersion(name, v)` | `get_version(name, version)` |
| All active values | `GetAll(ctx)` | `getAll()` | `get_all()` |
| Typed loading | `Load(ctx, &struct)` + `yily` tags | `load(schema)` | `load(DataclassType)` + `yily.Var` |
| Default timeout | 5 s | 5000 ms | 5.0 s |
| Custom transport | `*http.Client` | `fetch` | `http.client.HTTPConnection` |
| Connection reuse | pooled by `http.DefaultTransport` | pooled by `fetch` | persistent keep-alive connection |
| Proxy from environment | `http.ProxyFromEnvironment` | runtime-dependent | `urllib.request.getproxies()` + `set_tunnel()` |
| Redirects | followed, `Authorization` stripped cross-host | followed | followed, `Authorization` stripped cross-host |
| Cancellation | `context.Context` | `AbortSignal` | per-call `timeout` (see open question 2) |
| Errors | sentinel errors + `*APIError` | `YilyError` with `code` + `APIError` | `YilyError` with `code` + `APIError` |

## 4. Repository and Structure

The SDK lives in a dedicated repository: `github.com/yannick2009/yily-sdk-python`.

```text
.
├── pyproject.toml
├── README.md
├── CHANGELOG.md
├── LICENSE
├── src/
│   └── yily/
│       ├── __init__.py      # Public exports and package documentation
│       ├── py.typed         # PEP 561 marker: the package ships type hints
│       ├── _config.py       # Config validation and base URL normalization
│       ├── _client.py       # Client: get, get_version, get_all, load
│       ├── _http.py         # Persistent connection, request building, envelope parsing
│       ├── _loader.py       # Dataclass inspection and field mapping
│       ├── _convert.py      # String to Python type conversion, duration parser
│       ├── _utils.py        # Variable name normalization
│       └── errors.py        # YilyError, APIError, YilyErrorCode
├── tests/
└── examples/
```

Mapping to the six responsibilities required by guidelines §3:

| Guidelines component | Go SDK | Python module |
|---|---|---|
| Client | `client.go` | `_client.py`, `_http.py` |
| Configuration | `config.go` | `_config.py` |
| Loader | `loader.go` | `_loader.py`, `_convert.py` |
| Errors | `errors.go` | `errors.py` |
| Utilities | `utils.go` | `_utils.py` |
| Documentation | `doc.go` | `__init__.py` docstring + `README.md` |

Modules prefixed with `_` are private. The public surface is what `yily/__init__.py` re-exports: `Client`, `Config`, `Var`, `YilyError`, `APIError` and `YilyErrorCode`.

## 5. Public API

```python
@dataclass(frozen=True)
class Config:
    base_url: str
    environment_id: str
    token: str
    timeout: float = 5.0
    http_client: http.client.HTTPConnection | None = None


class Client:
    def __init__(self, config: Config) -> None: ...

    def get(self, name: str) -> str: ...
    def get_version(self, name: str, version: int) -> str: ...
    def get_all(self) -> dict[str, str]: ...
    def load(self, target: type[T]) -> T: ...

    def close(self) -> None: ...
    def __enter__(self) -> Self: ...
    def __exit__(self, *exc_info: object) -> None: ...
```

`Client(config)` mirrors Go's `NewClient(cfg Config)` as required by guidelines §4. Minimal example:

```python
import os
import yily

config = yily.Config(
    base_url="https://yily.example.com",
    environment_id="ENVxxxxxxxxxxxx",
    token=os.environ["YILY_TOKEN"],
)

with yily.Client(config) as client:
    api_key = client.get("API_KEY")
    legacy_key = client.get_version("API_KEY", 1)
    all_vars = client.get_all()
```

The application reads `os.environ` and passes the value explicitly. The SDK itself never reads environment variables, as required by guidelines §4.

A `Client` is immutable after construction. It holds one persistent connection, which `http.client` does not make thread-safe, so the client serializes requests behind an internal lock; sharing one client across threads is therefore safe but not concurrent. Applications needing real parallelism create one client per thread.

`close()` releases the connection, and the context manager calls it on exit. When `http_client` is provided, the SDK uses it but never closes it — its owner does.

## 6. Configuration and Authentication

### 6.1. Validation

`Config` is validated eagerly when the client is constructed, raising `YilyError` with the same codes as the JS SDK:

| Rule | Error code |
|---|---|
| `base_url` empty | `MISSING_BASE_URL` |
| `base_url` not an absolute `http`/`https` URL, or containing credentials, a query string or a fragment | `INVALID_BASE_URL` |
| `token` empty | `MISSING_TOKEN` |
| `token` not starting with `yily_`, or equal to `yily_` | `INVALID_TOKEN` |
| `environment_id` empty | `MISSING_ENVIRONMENT_ID` |
| `timeout` not a finite number | `INVALID_TIMEOUT` |

Surrounding whitespace is trimmed from every value. A zero or negative `timeout` selects the 5-second default, as in the other SDKs. The environment ID is treated as an opaque string and URL-encoded in request paths.

### 6.2. Base URL normalization

Trailing slashes are removed, one trailing `/api/v1` suffix is dropped, and exactly one `/api/v1` is appended. `https://yily.example.com`, `https://yily.example.com/` and `https://yily.example.com/api/v1` are therefore equivalent.

### 6.3. Authentication

Every request carries:

```http
Authorization: Bearer yily_<token>
Accept: application/json
```

A read-scoped PAT is required for applications. The token is never logged, never included in error messages and excluded from `repr(client)` and `repr(config)`.

## 7. Retrieving Variables

### 7.1. Batch endpoint

`get`, `get_version` and `load` use the read-only batch endpoint defined in guidelines §5:

```http
POST /api/v1/environments/{environmentID}/variables/values
Content-Type: application/json

{
  "variables": [
    { "name": "DB_HOST", "version": 2 },
    { "name": "DB_PORT" }
  ]
}
```

```json
{
  "status": 200,
  "message": "Variable values retrieved successfully",
  "data": { "DB_HOST": "localhost", "DB_PORT": "5432" }
}
```

`get` and `get_version` send a batch containing one variable. `load` sends one batch for every mapped field.

### 7.2. Selection rules

Before a request is sent, the SDK applies the same rules as the Go and JS SDKs:

1. **Name normalization**: names are upper-cased and each run of whitespace becomes one underscore (`"db host"` becomes `DB_HOST`), matching the server's convention.
2. **Empty names**: `get` and `get_version` raise `INVALID_VARIABLE_NAME` when the normalized name is empty.
3. **Versions**: `get_version` raises `INVALID_VERSION` when `version` is not a positive integer. An omitted version selects the active version.
4. **Deduplication**: identical selections are sent once, since the server rejects duplicate names with a 400. The same variable requested at two different versions raises `CONFLICTING_VARIABLE_VERSION`, as required by guidelines §6.
5. **Batch size**: the server accepts 1 to 1000 selections per request. See open question 1.

### 7.3. Results

- A requested name absent from `data` raises `VARIABLE_NOT_FOUND`.
- A variable without an active version is returned as an empty string, which is a valid value.
- A malformed response (non-object envelope, non-string values) raises `DECODE_FAILED`.
- Keys are copied into a plain `dict`, so server-provided names cannot affect anything other than the returned mapping.

### 7.4. `get_all`

`get_all()` performs two requests, as described in guidelines §5:

1. `GET /api/v1/environments/{environmentID}/variables` to list variable names.
2. One batch request for their active values.

An empty environment returns `{}` after the first request, without a second one. Because there are two requests, the result is not an atomic snapshot: a variable created or deleted in between may be missing or absent.

## 8. Typed Loading

### 8.1. Declaring the structure

The Go SDK maps struct fields with `yily` tags; the JS SDK uses a schema object. The idiomatic Python equivalent is a **dataclass** whose fields are mapped with `typing.Annotated` and `yily.Var`:

```python
from dataclasses import dataclass
from datetime import timedelta
from typing import Annotated

import yily


@dataclass(frozen=True)
class AppConfig:
    db_host: Annotated[str, yily.Var("DB_HOST")]
    db_port: Annotated[int, yily.Var("DB_PORT")]
    debug: Annotated[bool, yily.Var("DEBUG")]
    timeout: Annotated[timedelta, yily.Var("TIMEOUT")]
    legacy_key: Annotated[str, yily.Var("API_KEY", version=2)]


settings = client.load(AppConfig)
```

Mapping rules, aligned with the Go tags and JS schema:

- Only fields annotated with `yily.Var` are loaded. Other fields are ignored, as untagged Go fields are. They must have a default value, since `load` builds the instance.
- `yily.Var(name, version=N)` selects a specific version; `version` must be a positive integer, otherwise `INVALID_FIELD` is raised.
- Unknown or repeated options raise `INVALID_FIELD` rather than silently changing the selection, as required by guidelines §7.
- Two fields mapping the same variable with different versions raise `CONFLICTING_VARIABLE_VERSION`.
- `load` accepts a dataclass **type** and returns a new instance, as the JS SDK returns a new object. Passing anything else raises `INVALID_FIELD`.

### 8.2. Loading pipeline

1. Inspect the dataclass and collect the mapped fields.
2. Retrieve every value in one batch request.
3. Check that every variable is present; otherwise raise `VARIABLE_NOT_FOUND` naming the variable.
4. Convert every value.
5. Build the instance only if every step succeeded. A failure never returns a partially loaded object.

### 8.3. Supported types and conversion grammar

The SDK follows the JS SDK's conversion grammar, which reproduces Go's `strconv` and `time.ParseDuration` rules (Go additionally accepts hexadecimal floats, which neither the JS nor the Python SDK supports). Python's built-in `int()` and `float()` are more permissive (they accept surrounding whitespace and `1_000`), so the SDK validates the input against the same patterns as the JS SDK before converting it.

| Go type | JS type | Python annotation | Accepted values |
|---|---|---|---|
| `string` | `string` | `str` | any value, including empty |
| `int`, `int64` | `int`, `int64` | `int` | optional sign followed by digits (`^[+-]?\d+$`), within the signed 64-bit range |
| `float64` | `float64` | `float` | decimal and exponent notation, plus `nan`, `inf`, `infinity` with an optional sign (case-insensitive) |
| `bool` | `bool` | `bool` | `1`, `t`, `T`, `TRUE`, `true`, `True` / `0`, `f`, `F`, `FALSE`, `false`, `False` |
| `time.Duration` | `duration` | `datetime.timedelta` | Go duration syntax: `0`, `5s`, `250ms`, `1h30m`, `1.5h`, units `ns`, `us`, `µs`, `ms`, `s`, `m`, `h` |

Python has a single integer type, so Go's `int` and `int64` both map to `int`. The 64-bit range check keeps behavior identical to Go and JS.

An invalid value raises `INVALID_VALUE`; an annotation outside this table raises `UNSUPPORTED_TYPE`. Messages name the variable and the expected type, **never the value**, as required by guidelines §7.

## 9. Error Handling

### 9.1. Error classes

The Python SDK follows the JS SDK model: one base exception carrying a stable code, and a subclass for API responses.

```python
class YilyError(Exception):
    code: YilyErrorCode          # stable, machine-readable SDK code

class APIError(YilyError):
    status_code: int             # HTTP status of the response
    api_code: str | None         # server's `code` field, when present
```

`YilyErrorCode` is a `StrEnum` whose values are **identical** to the JS SDK codes:

| Group | Codes |
|---|---|
| Configuration | `MISSING_BASE_URL`, `INVALID_BASE_URL`, `MISSING_TOKEN`, `INVALID_TOKEN`, `MISSING_ENVIRONMENT_ID`, `INVALID_TIMEOUT` |
| Loading and selection | `INVALID_FIELD`, `INVALID_VARIABLE_NAME`, `INVALID_VERSION`, `CONFLICTING_VARIABLE_VERSION`, `UNSUPPORTED_TYPE`, `INVALID_VALUE`, `VARIABLE_NOT_FOUND` |
| Transport and API | `REQUEST_FAILED`, `ENCODE_FAILED`, `DECODE_FAILED`, `API_ERROR`, `UNAUTHORIZED`, `NOT_FOUND` |

The JS-only `INVALID_FETCH` code has no Python equivalent, since `http_client` is type-checked.

### 9.2. Mapping API responses

As in the Go and JS SDKs:

- Any non-2xx response raises `APIError` with `status_code` and, when the body is a Yily envelope, the server's `code` as `api_code` (for example `VARIABLE_VERSION_NOT_FOUND` or `ENVIRONMENT_NOT_FOUND`).
- `code` is `UNAUTHORIZED` for HTTP 401, `NOT_FOUND` for HTTP 404, and `API_ERROR` otherwise.
- When the body is not a valid envelope, the error falls back to the HTTP status and reason phrase.
- Network failures and timeouts raise `YilyError` with `REQUEST_FAILED`, chaining the original exception through `__cause__`.

With `http.client`, a non-2xx response is an ordinary `HTTPResponse` rather than an exception, so the status is read from `response.status` and mapped to `APIError`. Transport-level failures — `OSError` and its `ConnectionError` and `TimeoutError` subclasses, plus `http.client.HTTPException` — become `REQUEST_FAILED` after the single reconnection attempt described in section 10.2.

```python
try:
    api_key = client.get("API_KEY")
except yily.APIError as error:
    log.error("Yily API error %s (%s)", error.status_code, error.api_code)
except yily.YilyError as error:
    if error.code is yily.YilyErrorCode.VARIABLE_NOT_FOUND:
        ...
    raise
```

## 10. HTTP Transport and Security

Guidelines §8 require the language's standard HTTP client with no additional HTTP dependencies. The standard library offers two layers: `urllib.request`, and the `http.client` module it is built on. The SDK uses **`http.client`**, because it is the layer that reuses connections.

### 10.1. Why `http.client` rather than `urllib.request`

Measured against a local `ThreadingHTTPServer`, three sequential requests produce:

| Transport | TCP connections opened |
|---|---|
| `urllib.request` | **3** (one per request) |
| `http.client`, connection reused | **1** |

`urllib.request` sets `Connection: close` on every request, so it cannot keep a connection alive. `http.client` speaks HTTP/1.1 keep-alive and reuses the socket, matching Go's `http.DefaultTransport` and the JS SDK's `fetch`. Using it keeps the SDK dependency-free *and* achieves connection parity with the other SDKs.

A second reason concerns redirects. The Go SDK follows them but drops `Authorization` when the target is not the same host, so the token is never sent to a third party. `urllib.request` follows redirects **and forwards the token across hosts**, measured against two local servers on different hostnames:

```text
Authorization received at the redirect target: 'Bearer yily_SECRET_TOKEN'
```

Matching Go therefore requires implementing the redirect hop explicitly. `http.client` never follows redirects on its own, which makes it the right layer for that: the SDK sees each `3xx`, decides whether to follow, and controls exactly which headers are carried over (§10.3).

The one capability `http.client` lacks is proxy discovery, which §10.4 restores explicitly.

### 10.2. Transport

```python
connection = http.client.HTTPSConnection(
    host, port,
    timeout=timeout,
    context=ssl.create_default_context(),
)

with self._lock:
    connection.request(
        "POST", path,
        body=json.dumps(payload).encode(),
        headers={
            "Authorization": f"Bearer {token}",
            "Content-Type": "application/json",
            "Accept": "application/json",
        },
    )
    response = connection.getresponse()
    body = response.read()
```

- **No additional dependency**: the SDK has zero runtime dependencies.
- **Connection reuse**: one connection per client, kept alive across calls and closed by `close()`.
- **Stale connections**: a server or proxy may close an idle keep-alive connection. When a request fails with `http.client.RemoteDisconnected`, `BadStatusLine` or `ConnectionError` **before any response byte is read**, the SDK reconnects and retries that request once. This is recovery from a closed socket, not a retry policy: a request that reached the server and failed is never replayed, so behavior stays identical to Go and JS, which perform no retries.
- **Timeout**: set on the connection and applied to connect, send and read, defaulting to 5 seconds, matching Go and JS.
- **TLS verification**: `ssl.create_default_context()` verifies certificates and hostnames. It is never disabled, and no option is exposed to disable it.
- **Redirects**: followed, with the token protected. See §10.3.
- **No automatic retries**: neither the Go nor the JS SDK retries, so this one does not either.
- **HTTPS**: required outside local development, so PATs and values are protected in transit.
- **No logging of secrets**: the SDK returns values to the caller and never logs, caches or persists them. It does not log anything by default.
- **Token revocation**: a password recovery on the server revokes every PAT. Applications then receive `UNAUTHORIZED` and need a new token.

### 10.3. Redirects

The SDK follows redirects, as the Go and JS SDKs do, and reproduces Go's safety rule rather than Python's default behavior:

1. A `3xx` response carrying a `Location` header is followed, up to **10 hops**, matching Go's limit. Beyond that an `APIError` is raised.
2. `Authorization` is carried over **only** when the target is the same host as the previous request, or a subdomain of it. This is Go's `isDomainOrSubdomain` rule. On any other host the header is dropped, so the PAT is never sent to a third party.
3. `Authorization` is also dropped when the scheme downgrades from `https` to `http`, so a redirect cannot push the token onto a plaintext connection.
4. A `303`, or a `301`/`302` answering a `POST`, becomes a `GET` with no body, as HTTP requires. The batch endpoint is a `POST`, so a redirecting instance would turn it into a `GET` the API does not serve; the resulting `404`/`405` surfaces as an `APIError`, which is the correct signal that `base_url` points at the wrong place.

This hop is implemented in the SDK rather than delegated, because `urllib.request` forwards `Authorization` across hosts (§10.1) and `http.client` does not follow redirects at all. Handling it explicitly is what makes the Go rule reproducible.

In practice a correctly configured Yily instance never redirects. The common case is a `base_url` of `http://…` in front of a proxy that redirects to `https://…`: the first request has already travelled in plaintext, so the SDK drops the token on the hop and the request fails with `UNAUTHORIZED`, pointing the user at the real problem instead of silently succeeding.

### 10.4. Proxy support

Go's `http.DefaultTransport` honors `HTTP_PROXY`, `HTTPS_PROXY` and `NO_PROXY` through `ProxyFromEnvironment`. `http.client` has no equivalent, so the SDK restores parity using `urllib.request.getproxies()`, which is standard library and reads the same variables (plus the system proxy configuration on Windows and macOS):

```python
proxies = urllib.request.getproxies()
proxy = proxies.get("https") if scheme == "https" else proxies.get("http")

if proxy and not urllib.request.proxy_bypass(host):
    parsed = urllib.parse.urlsplit(proxy)
    connection = http.client.HTTPSConnection(parsed.hostname, parsed.port, timeout=timeout, context=ssl_context)
    connection.set_tunnel(host, port)
else:
    connection = http.client.HTTPSConnection(host, port, timeout=timeout, context=ssl_context)
```

`set_tunnel` issues a `CONNECT`, so TLS is still terminated at the Yily instance and the proxy never sees the PAT or any value.

Reading these variables does not conflict with guidelines §4, which forbids an SDK from loading its **credentials** — base URL, environment ID and token — from the environment. Those three still come from `Config` only. Proxy configuration is network plumbing, and honoring it is what Go already does.

## 11. Testing

Guidelines §9 require the language's standard HTTP test server. Tests therefore use **`http.server.ThreadingHTTPServer`** bound to an ephemeral port in a background thread, with no HTTP mocking library.

The suite mirrors the existing Go and JS tests so the three SDKs are checked against the same cases:

- Configuration validation and every configuration error code.
- Base URL and variable name normalization.
- `get`, `get_version`, `get_all`, including the empty-environment short-circuit.
- Batch deduplication and version conflicts.
- Missing variables and empty values.
- Every conversion type, including the boundary cases of the JS tests (64-bit limits, `nan`/`inf`, Go duration grammar).
- API errors with and without an envelope, 401/404 mapping, network failures and timeouts.
- Redirect following: the hop is performed, the 10-hop limit is enforced, `Authorization` is carried over on a same-host or subdomain target, and **dropped** on any other host and on an `https` to `http` downgrade. The cross-host case asserts on the headers recorded by a second test server.
- Timeout handling, using a handler that sleeps past the configured timeout.
- **Connection reuse**: several sequential calls on one client reach the server over a single TCP connection, asserted on the recorded source ports.
- **Stale-connection recovery**: a server that closes an idle keep-alive connection causes exactly one transparent reconnection, and a request that already reached the server is never replayed.
- `load` never returning a partially loaded object.

Tools: `pytest` as the test runner, with no HTTP mocking dependency. Static checks use `mypy --strict` and `ruff`. The CI matrix covers every supported Python version on Linux, with one macOS and one Windows job. An integration job runs the examples against the official Yily Docker image (`deploy/docker`).

## 12. Packaging and Dependencies

- **Python**: 3.11+ (needed for `enum.StrEnum` and `typing.Self`; 3.10 can be supported with small compatibility shims if maintainers prefer).
- **Runtime dependencies**: **none**. Test and development tools are not installed by default.
- **Distribution**: published on PyPI as `yily-sdk` (the import name is `yily`), following the `yily-sdk-js` naming.
- **Build**: `pyproject.toml` with `hatchling`, `src/` layout, `py.typed` marker; development with `uv`.
- **Release**: semantic versioning, changelog, and PyPI publication from GitHub Actions using Trusted Publishing, so no long-lived PyPI token is stored.
- **Server compatibility**: requires a Yily server providing the batch values endpoint with per-variable versions, like the other SDKs.

## 13. Usage Examples

### 13.1. Script or CI job

```python
import os
import yily

config = yily.Config(
    base_url=os.environ["YILY_URL"],
    environment_id=os.environ["YILY_ENVIRONMENT_ID"],
    token=os.environ["YILY_TOKEN"],
)

with yily.Client(config) as client:
    database_url = client.get("DATABASE_URL")
```

### 13.2. Typed configuration at startup

```python
client = yily.Client(config)

try:
    settings = client.load(AppConfig)
except yily.YilyError as error:
    raise SystemExit(f"Cannot load configuration from Yily: {error}") from error
finally:
    client.close()
```

### 13.3. Django `settings.py`

```python
import os
import yily

_config = yily.Config(
    base_url=os.environ["YILY_URL"],
    environment_id=os.environ["YILY_ENVIRONMENT_ID"],
    token=os.environ["YILY_TOKEN"],
)

with yily.Client(_config) as _client:
    _values = _client.get_all()

SECRET_KEY = _values["SECRET_KEY"]
DATABASE_URL = _values["DATABASE_URL"]
```

## 14. Python-Specific Topics for Discussion

These ideas do not exist in the Go or JS SDKs. Each one is independent, builds on the core without changing its behavior, and can be accepted, postponed or dropped. None of them is assumed by the roadmap in section 15.

| Topic | Why it fits Python | Effect on the core | Guidelines impact |
|---|---|---|---|
| Keyword-argument shorthand (`Client(base_url=..., ...)`) | Building a `Config` first is slightly verbose for a one-off script. | Thin overload delegating to `Config`. | None; `Config` stays the documented form required by §4. |
| Per-call `timeout=` override | Python has no `context.Context`; a per-call override is the closest equivalent for a long `get_all`. | Optional keyword argument, default unchanged. | Relates to §8's cancellation requirement; see open question 2. |
| `AsyncClient` | FastAPI, Starlette and async workers are common. | Same methods as coroutines, implemented with `asyncio.to_thread` around the sync transport, so no HTTP dependency is added. | Must not introduce an async HTTP dependency, which would violate §8. |
| Pydantic support in `load` | Pydantic is the most common configuration library in Python. | Optional extra (`pip install "yily-sdk[pydantic]"`): values are fetched as for dataclasses, then validated by the model. Never a runtime dependency. | Allowed as a language-specific choice provided §10's minimalism holds. |
| `get_many(names)` | Avoids N requests when a few values are needed without a dataclass. | One batch request, same selection rules as `load`. | Adds a method beyond §4's four operations; needs maintainer approval. |
| Optional fields (`X \| None`, defaults) | Common pattern in Python configuration. | Would differ from Go and JS, where a missing variable is always an error. | Conflicts with §7; proposed only if maintainers want it for all SDKs. |

## 15. Roadmap

The core comes first and must match the Go and JS SDKs before anything else is added.

| Phase | Content | Release |
|---|---|---|
| **1. Foundation** | Repository setup (`pyproject.toml`, `ruff`, `mypy --strict`, CI), configuration validation, `http.client` transport with keep-alive and proxy support, envelope parsing, error classes and codes. | — |
| **2. Core parity** | `get`, `get_version`, `get_all`, `load` for dataclasses with the full conversion grammar. Test suite mirroring the Go and JS tests. README. | `0.1.0` |
| **3. Stable release** | Integration tests against the Docker image, documentation site, PyPI Trusted Publishing, API freeze. | `1.0.0` |

Any item from section 14 is scheduled only after maintainers approve it, and never ahead of core parity.

## 16. Open Questions

1. **Batches above 1,000 variables.** The server accepts at most 1,000 selections per request, and neither existing SDK splits larger batches, so `get_all` on a very large environment gets a 400 error. Should all SDKs split batches, or is this limit acceptable?
2. **Cancellation mechanism.** Detailed below.
3. **Minimum Python version**: 3.11, or 3.10 with compatibility shims?
4. **Package name**: `yily-sdk` on PyPI, or `yily-sdk-python` to match the repository name?
5. **Which topics from section 14**, if any, should be part of the first releases?

### 16.1. Cancellation: the problem, the proposed answer, and the alternative

**The problem.** Guidelines §8 require request cancellation through the language's context or cancellation mechanism. Go passes a `context.Context` to every method and JS passes an `AbortSignal`, so both can abort a request already in flight. Synchronous Python has no equivalent: `http.client` accepts a timeout, which is a limit fixed in advance, not a stop button. An application receiving `SIGTERM` during a `load()` can abort immediately in Go, but must wait for the timeout to expire in Python.

**Proposed answer: the per-call timeout, with no cancellation object.**

The timeout is the closest standard-library match, it already satisfies the configurable-timeout part of §8, and it keeps the four-method API unchanged. The cost is bounded and small for this SDK: configuration is read at startup, `get` and `load` perform one request and `get_all` two, so the worst case is a single timeout — 5 seconds by default, and the application chooses that number. Applications needing a tighter shutdown budget lower `timeout` in `Config`.

**Alternative: accept an explicit cancellation object.**

`Config` or each method would take a `threading.Event`; the SDK would close the socket when it is set, aborting the request in flight.

| | Per-call timeout (proposed) | Explicit cancellation object |
|---|---|---|
| Aborts a request in flight | No — waits for the timeout | Yes |
| Worst-case shutdown delay | the configured timeout | immediate |
| API surface | unchanged | one extra parameter on `Config` or on all four methods |
| Implementation | none beyond the timeout | a watcher thread or a `selectors` loop around the socket, plus its own failure modes |
| Conceptual parity with Go and JS | partial: bounded wait, no explicit cancel | close: an object that aborts |
| Fits §10 minimalism | yes | adds machinery for a case that is rare in a startup-time SDK |

**What we would like decided.** We propose shipping the timeout only, and adding a cancellation object later if real usage shows the shutdown delay matters. If maintainers consider §8 to require an explicit cancellation primitive for parity, we will add the `threading.Event` variant to the core rather than leaving it to section 14.

## 17. Design Principles

- **Guidelines first**: the cross-language specification settles every question it covers.
- **Parity**: same behavior, validation rules and error codes as the Go and JS SDKs.
- **Read-only**: configuration retrieval only, with no later write phase.
- **Simplicity**: four methods covering every use case.
- **Pythonic**: context managers, type hints, dataclasses, `Annotated`, exceptions.
- **Zero runtime dependencies**: standard library only.
- **Safe by default**: TLS verification, no redirects, no logging of values.

The goal is a small, well-typed package that lets a Python application go from a Yily token to a validated configuration object in a few lines, with the same behavior as the other official SDKs.
