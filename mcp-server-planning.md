# MCP Server Planning: SkyNotes Weather MCP Server

**Assignment:** Planning an MCP Server for a RESTful Application
**Builds on:** Module 4, Assignment 3 – Planning a RESTful API with Fetch GET (`restful-api-planning`)
**Repository:** `mcp-server-planning`
**Author:** _Your Name_  **Date:** December 8, 2026

---

## Overview

This document plans a **Model Context Protocol (MCP) server** that lets an AI model work
with **SkyNotes**, the RESTful API I planned in Module 4. SkyNotes is a Python (Flask)
service that consumes the public **Open-Meteo** weather and geocoding APIs. It lets a user
look up the weather and keep a list of **favorite locations with notes**, much like the
sticky notes in the Flask Notes API example.

The work has two parts, as the assignment asks:

1. **Extend the RESTful API** so that its `favorites` resource supports all four CRUD
   operations: GET, POST, PUT and DELETE (see section a).
2. **Design an MCP server** that talks to that REST API and exposes it to an AI client as
   **tools**, **resources** and **prompts** (sections b–f).

```
┌─────────────────────┐  JSON-RPC 2.0  ┌──────────────────────┐  async HTTP  ┌───────────────────┐  HTTPS  ┌────────────┐
│ MCP Host (LLM app)  │◄─────────────►│ SkyNotes MCP Server   │◄────────────►│ SkyNotes REST API │◄───────►│ Open-Meteo │
│  + MCP Client       │ stdio /        │ (Python, FastMCP)     │  httpx       │ (Flask, Module 4) │  GET    │ public API │
│ (Claude Desktop,    │ streamable-http│ @tool @resource       │  GET/POST/   │ /api/...          │         └────────────┘
│  MCP Inspector)     │                │ @prompt               │  PUT/DELETE  │ favorites store   │
└─────────────────────┘                └──────────────────────┘              └───────────────────┘
```

The MCP server is a **thin adapter**. Business rules, storage and caching stay in the REST
API, so the web client (built with `fetch()`) and the AI client share one source of truth.

---

## a. Underlying API Selection

### Public API chosen: Open-Meteo

- **What it is:** [Open-Meteo](https://open-meteo.com/) is a free, open weather API listed
  under *Weather* in the [Public APIs repository](https://github.com/public-apis/public-apis).
  It provides current conditions and forecasts (`api.open-meteo.com/v1/forecast`) and a
  geocoding service that turns a place name into coordinates
  (`geocoding-api.open-meteo.com/v1/search`).
- **Purpose in SkyNotes:** SkyNotes wraps Open-Meteo, adds simpler units and wording
  ("Overcast" instead of weather code 3), and stores the user's favorite locations.

### Why it suits an AI model

- **No API key and no personal data.** The model can call it safely, with no secrets that could leak.
- **Simple, predictable inputs.** A place name or a latitude/longitude, a number of days and a unit system. These are easy for a model to pull out of a natural-language question.
- **Small, structured JSON.** Responses fit easily into the model's context.
- **Useful for real questions.** "Should I bike tomorrow?" and "Which of my saved cities is warmest?" need several calls and some reasoning, which is exactly what MCP tools are for.
- **Read-heavy, with a safe write area.** Weather data is read-only. The only data that changes is the user's own favorites list, which makes it a clear example of GET versus POST/PUT/DELETE.

### Extended RESTful API (full CRUD)

The Module 4 plan focused on GET. It is now extended so that the **`favorites`** resource
supports all four CRUD operations:

| CRUD | Method | Endpoint | Request body | Success response | Errors |
|---|---|---|---|---|---|
| — | GET | `/api/health` | — | `200 {"status":"ok","version":"1.1"}` | — |
| Read | GET | `/api/locations/search?name={q}&count={n}` | — | `200 [ {name, country, lat, lon, timezone} ]` | 400, 502 |
| Read | GET | `/api/weather/current?lat=&lon=&units=` | — | `200 {temperature, conditions, wind_speed, ...}` | 400, 502 |
| Read | GET | `/api/weather/forecast?lat=&lon=&days=&units=` | — | `200 {days:[{date, high, low, precip_prob, conditions}]}` | 400, 502 |
| Read | GET | `/api/favorites` | — | `200 [ favorite, ... ]` | — |
| Read | GET | `/api/favorites/{id}` | — | `200 favorite` | 404 |
| **Create** | **POST** | `/api/favorites` | `{name, lat, lon, note}` | `201 favorite` + `Location: /api/favorites/{id}` | 400, 409 duplicate |
| **Update** | **PUT** | `/api/favorites/{id}` | `{name, lat, lon, note}` (full replacement) | `200 favorite` | 400, 404 |
| **Delete** | **DELETE** | `/api/favorites/{id}` | — | `204 No Content` | 404 |

A `favorite` looks like this:

```json
{ "id": 3, "name": "Boston", "lat": 42.36, "lon": -71.06, "note": "Office – check before biking",
  "created_at": "2026-12-08T17:30:00Z", "updated_at": "2026-12-08T17:30:00Z" }
```

Validation rules, shared with the Module 4 web form: `name` is 1–60 characters, `lat` is
from −90 to 90, `lon` is from −180 to 180, `note` is at most 200 characters, and `days` is from 1 to 7.

### REST principles: the foundation for MCP

- **Resource identification:** every piece of data has its own URI. Each favorite lives
  at `/api/favorites/{id}`, and weather is identified by its query parameters
  (`lat`, `lon`, `days`). These URIs map one-to-one onto MCP resource URIs such as
  `skynotes://favorites/{id}` (section b).
- **Statelessness:** the server keeps no session between requests. Each request carries
  everything needed to answer it (coordinates, units, an id). This lets every MCP tool call
  be independent: the MCP server can turn any single tool call into one self-contained HTTP
  request without remembering earlier calls.
- **Standard HTTP methods:** GET is safe and read-only, POST creates, PUT replaces (and is
  idempotent), and DELETE removes. MCP tool annotations reuse these meanings (section b).
- **Standard status codes:** 200/201/204 for success and 400/404/409/5xx for errors, which
  the MCP server turns into readable messages (section c).

---

## b. MCP Capability Mapping

### MCP protocol principles used

- **JSON-RPC 2.0 messages.** Every exchange between client and server is a JSON-RPC 2.0
  message. The session starts with `initialize`, where both sides announce their
  capabilities (this server declares `tools`, `resources` and `prompts`). The client then
  discovers what is available with `tools/list`, `resources/list`,
  `resources/templates/list` and `prompts/list`, and uses it with `tools/call`,
  `resources/read` and `prompts/get`. Each request has an `id`, and the matching response
  carries either a `result` or an `error`.
- **Transport:**
  - **stdio (development and local use).** The host starts the server as a subprocess and
    exchanges newline-delimited JSON-RPC messages over stdin and stdout. It needs no network
    port, which makes it the simplest and safest choice for Claude Desktop and MCP Inspector.
    Logs must go to **stderr**, because stdout carries the protocol.
  - **Streamable HTTP (deployment).** For a hosted server, the same code runs with
    `transport="streamable-http"`. The client POSTs JSON-RPC messages to a single endpoint
    (`/mcp`), and the server can reply with plain JSON or stream several messages back as
    Server-Sent Events. It replaces the older standalone **SSE** transport, which is
    deprecated, so SSE is not used.
- **Resource URIs.** A custom scheme, `skynotes://`, has a path for each REST resource:
  fixed URIs (`skynotes://favorites`) for whole collections, and **URI templates**
  (`skynotes://favorites/{id}`, `skynotes://forecast/{lat}/{lon}`) so the model can find and
  ask for just one specific piece of data.
- **Who controls what:** **tools** are *model-controlled* (the LLM decides to call them),
  **resources** are *application-controlled* (the host attaches them as context), and
  **prompts** are *user-controlled* (the user picks a template, for example as a slash command).

### Tools (`@mcp.tool()`)

Each tool's name, docstring (description) and typed parameters become the JSON Schema
the model sees in `tools/list`. Returning Pydantic models gives the client both a readable
`text` block and machine-readable `structuredContent`.

| Tool | Parameters (input schema) | Returns | REST call | Annotations |
|---|---|---|---|---|
| `search_location` | `query: str` (2–100 chars), `limit: int = 5` (1–10) | `list[Location]` {name, country, lat, lon, timezone} | GET `/api/locations/search` | readOnly |
| `get_current_weather` | `lat: float` (−90..90), `lon: float` (−180..180), `units: "metric"\|"imperial" = "metric"` | `CurrentWeather` {temperature, feels_like, conditions, wind_speed, humidity, units} | GET `/api/weather/current` | readOnly |
| `get_forecast` | `lat`, `lon`, `days: int = 3` (1–7), `units` | `Forecast` {days: [{date, high, low, precip_prob, conditions}]} | GET `/api/weather/forecast` | readOnly |
| `list_favorites` | none | `list[Favorite]` | GET `/api/favorites` | readOnly |
| `get_favorite` | `favorite_id: int` (≥1) | `Favorite` | GET `/api/favorites/{id}` | readOnly |
| `create_favorite` | `name: str` (1–60), `lat`, `lon`, `note: str = ""` (≤200) | `Favorite` (with new `id`) | **POST** `/api/favorites` | not readOnly, not idempotent |
| `update_favorite` | `favorite_id: int`, `name`, `lat`, `lon`, `note` | `Favorite` | **PUT** `/api/favorites/{id}` | not readOnly, idempotent |
| `delete_favorite` | `favorite_id: int` | `{deleted: true, id}` | **DELETE** `/api/favorites/{id}` | **destructive**, idempotent |

Read tools also exist for data that resources cover (such as `list_favorites`), because
resources are attached by the *application*, while the *model* can only fetch data on its
own through tools.

### Resources (`@mcp.resource(uri)`)

Resources are **read-only**. Each one maps to a **GET** request on the REST API (or to static data).

| Resource URI | Kind | MIME type | Underlying GET | Purpose |
|---|---|---|---|---|
| `skynotes://favorites` | Fixed | `application/json` | GET `/api/favorites` | The user's saved locations as context |
| `skynotes://favorites/{id}` | Template | `application/json` | GET `/api/favorites/{id}` | One saved location |
| `skynotes://forecast/{lat}/{lon}` | Template | `application/json` | GET `/api/weather/forecast?lat=&lon=&days=3` | A 3-day forecast snapshot for a location |
| `skynotes://weather-codes` | Fixed, static | `application/json` | none (cached at start-up) | WMO weather code → description table |
| `skynotes://status` | Fixed | `application/json` | GET `/api/health` | API health and version |

**Caching:** `skynotes://weather-codes` never changes, so it is loaded once. Forecast
snapshots are cached for 10 minutes on the REST side, which also respects Open-Meteo's
fair-use limits. After a create, update or delete, the server sends
`notifications/resources/updated` for `skynotes://favorites` so subscribed clients
refresh their copy.

### Prompts (`@mcp.prompt()`)

Prompts are user-chosen templates. They tell the model **what context it is in and what
inputs a task needs** before it calls any tool.

| Prompt | Arguments | What it sets up |
|---|---|---|
| `weather-checkin` | `city` (required), `units` (optional) | A short briefing: resolve the city, get current weather and a 3-day forecast, end with a clothing tip |
| `plan-outdoor-activity` | `activity` (required), `city` (required), `when` (optional) | Rate conditions as good, acceptable or poor, give the reasons, and suggest a better day if needed |
| `save-favorite` | `place` (optional), `note` (optional) | Collects the fields a favorite needs, confirms them with the user, *then* lets the model call `create_favorite` |
| `compare-favorites` | none | Attaches `skynotes://favorites` and asks the model to rank saved locations by today's weather |

How prompts help: each template names the tools to use, the inputs they need (city →
coordinates through `search_location`, `days` from 1 to 7, the unit system), and the
format of the answer. The model therefore asks for anything missing instead of guessing
(see section d).

---

## c. Interaction Data Flow (Textual)

### Sequence: "Should I bike to work in Boston tomorrow morning?"

1. **Start-up.** The host (for example Claude Desktop) launches the MCP server and its
   **MCP client** sends `initialize`. The server replies with its name, version and
   capabilities.
2. **Discovery.** The client calls `tools/list`, `resources/list` and `prompts/list`, and
   passes the tool schemas to the **model**.
3. **The model plans.** It decides it needs coordinates first and sends
   `tools/call search_location {"query":"Boston","limit":1}`.
4. **The server validates** the arguments against the schema (see *Validation flow* below).
5. **The server makes an async REST call:** `GET /api/locations/search?name=Boston&count=1` with `httpx.AsyncClient`.
6. **The REST API calls Open-Meteo**, normalizes the data and returns JSON.
7. **The server maps the response** into an MCP `CallToolResult` (text plus `structuredContent`) and replies.
8. **The model calls the next tool,** `get_forecast {"lat":42.36,"lon":-71.06,"days":2,"units":"imperial"}`, and steps 4–7 repeat.
9. **The model writes the answer** for the user, for example: "Tomorrow morning: 30°F with a 70% chance of rain, not great for biking."

JSON-RPC exchange for step 8:

```json
→ {"jsonrpc":"2.0","id":7,"method":"tools/call",
   "params":{"name":"get_forecast","arguments":{"lat":42.36,"lon":-71.06,"days":2,"units":"imperial"}}}

← {"jsonrpc":"2.0","id":7,"result":{
     "content":[{"type":"text","text":"Forecast for 42.36, -71.06 (2 days): Tue 41/29°F, rain 70%; Wed 45/33°F, rain 10%"}],
     "structuredContent":{"days":[{"date":"2026-12-09","high":41,"low":29,"precip_prob":70,"conditions":"Rain"},
                                  {"date":"2026-12-10","high":45,"low":33,"precip_prob":10,"conditions":"Partly cloudy"}]},
     "isError":false}}
```

### Asynchronous HTTP inside tools

- Every tool is an `async def` function that uses one shared **`httpx.AsyncClient`**,
  created when the server starts (in its *lifespan*) with
  `base_url=SKYNOTES_API_URL`, a 10-second timeout and default headers
  (`Accept: application/json`, plus `Authorization: Bearer …` if the REST API needs a key).
- `await client.get(...)` lets the server handle other JSON-RPC messages while it waits on
  the network, so one slow call does not block the others.
- GET requests are retried **once** with a short backoff when a timeout or 502/503 occurs.
  POST, PUT and DELETE are **never** retried automatically, so a write cannot happen twice.

### Statelessness

- A tool uses **only its own arguments** and the shared HTTP client. There is no "current
  city", no session variable and no memory of earlier calls.
- Anything that has to carry over between calls (such as the coordinates returned by
  `search_location`) is carried by the **model**, which passes it as arguments to the next tool.
- This matches the stateless REST API. Any tool call can be repeated, reordered or sent to
  another server instance with the same result, which makes the server easy to test and to scale.

### Validation flow

```
JSON-RPC request ──► 1. Protocol check (valid JSON-RPC, known method)      ──✗──► JSON-RPC error -32600/-32601
                     2. Tool lookup (name exists?)                         ──✗──► JSON-RPC error -32602
                     3. Schema validation (Pydantic: types, ranges, lengths) ─✗──► tool result isError=true + message
                     4. Business checks in the tool body (e.g. lat/lon pair) ─✗──► tool result isError=true + message
                     5. Downstream REST call (only now)                    ──✗──► mapped REST error (see below)
                     6. Map JSON → CallToolResult                          ──✓──► result
```

No request reaches the REST API until steps 1–4 pass, so the API never sees malformed input from the model.

### Decorator implementation details

```python
# src/skynotes_mcp/server.py
import os
from contextlib import asynccontextmanager
from typing import Annotated, Literal

import httpx
from pydantic import BaseModel, Field
from mcp.server.fastmcp import FastMCP, Context
from mcp.server.fastmcp.exceptions import ToolError

API_URL = os.getenv("SKYNOTES_API_URL", "http://localhost:5000")

@asynccontextmanager
async def lifespan(server):
    async with httpx.AsyncClient(base_url=API_URL, timeout=10.0,
                                 headers={"Accept": "application/json"}) as client:
        yield {"http": client}                       # shared, stateless HTTP client

mcp = FastMCP("skynotes-weather", lifespan=lifespan)

class ForecastDay(BaseModel):
    date: str
    high: float
    low: float
    precip_prob: int
    conditions: str

class Forecast(BaseModel):
    days: list[ForecastDay]

Lat = Annotated[float, Field(ge=-90, le=90, description="Latitude in decimal degrees")]
Lon = Annotated[float, Field(ge=-180, le=180, description="Longitude in decimal degrees")]

@mcp.tool()   # name = function name; description = docstring; schema = type hints
async def get_forecast(
    lat: Lat,
    lon: Lon,
    days: Annotated[int, Field(ge=1, le=7, description="Number of days, 1-7")] = 3,
    units: Literal["metric", "imperial"] = "metric",
    ctx: Context = None,
) -> Forecast:
    """Get a daily weather forecast (high, low, chance of precipitation, conditions)
    for a location. Use search_location first if you only have a place name."""
    http: httpx.AsyncClient = ctx.request_context.lifespan_context["http"]
    data = await call_api(http, "GET", "/api/weather/forecast",
                          params={"lat": lat, "lon": lon, "days": days, "units": units})
    return Forecast(**data)                          # -> text + structuredContent

@mcp.tool(annotations={"destructiveHint": True, "idempotentHint": True})
async def delete_favorite(favorite_id: Annotated[int, Field(ge=1)], ctx: Context = None) -> dict:
    """Permanently delete a saved favorite location by its id."""
    http = ctx.request_context.lifespan_context["http"]
    await call_api(http, "DELETE", f"/api/favorites/{favorite_id}")
    return {"deleted": True, "id": favorite_id}

@mcp.resource("skynotes://favorites/{favorite_id}", mime_type="application/json")
async def favorite_resource(favorite_id: int) -> str:
    """One saved favorite location (read-only; maps to GET /api/favorites/{id})."""
    ...

@mcp.prompt(name="weather-checkin")
def weather_checkin(city: str, units: str = "metric") -> str:
    return (f"Give me a weather check-in for {city}. First call search_location to get "
            f"coordinates; if several places match, ask me which one. Then call "
            f"get_current_weather and get_forecast (days=3, units={units}). Summarize in "
            f"3 bullets and end with one clothing tip. Do not create or change favorites.")

if __name__ == "__main__":
    mcp.run()                          # stdio; mcp.run(transport="streamable-http") when hosted
```

### Dynamic context and error handling

**Mapping successful responses:**
- A JSON object or list from the REST API is validated into a **Pydantic model**
  (`Forecast`, `Favorite`, …). FastMCP returns it both as `structuredContent` (for clients
  and code) and as a `text` content block (for the model).
- Large responses are trimmed to the fields the model needs (for example, hourly arrays are dropped) to save context space.
- Units are always included (`"units": {"temperature": "°F"}`) so the model never has to guess them.
- Resources return the JSON text with `mimeType: application/json`.

**Error propagation:** one helper, `call_api()`, turns every REST failure into a
`ToolError`. FastMCP sends that back as a normal tool result with `isError: true` and a
readable message, so the model can read it and react, instead of a protocol crash.

```python
async def call_api(http, method, path, **kw):
    try:
        r = await http.request(method, path, **kw)
    except httpx.TimeoutException:
        raise ToolError("The SkyNotes API did not respond within 10 seconds. Try again in a moment.")
    except httpx.ConnectError:
        raise ToolError("The SkyNotes API is offline. Tell the user the weather service is unavailable.")
    if r.status_code >= 500:
        detail = r.json().get("error", "") if r.headers.get("content-type", "").startswith("application/json") else ""
        raise ToolError(f"The SkyNotes API had an internal error (HTTP {r.status_code}) while handling "
                        f"{method} {path}. {detail} This is not caused by your input. "
                        f"Retry once; if it fails again, tell the user the service is having problems.")
    if r.status_code == 404:
        raise ToolError(f"Nothing found at {path}. If you used a favorite id, call list_favorites to see valid ids.")
    if r.status_code in (400, 422):
        raise ToolError(f"The API rejected the input: {r.json().get('error')}. Correct the arguments and try again.")
    if r.status_code == 409:
        raise ToolError("A favorite with that name already exists. Use update_favorite instead.")
    if r.status_code == 429:
        raise ToolError("Rate limit reached. Wait about a minute before calling again.")
    return r.json() if r.content else {}
```

Example: the REST API returns **500** for `GET /api/weather/forecast`. The model receives:

```json
{"content":[{"type":"text","text":"The SkyNotes API had an internal error (HTTP 500) while handling GET /api/weather/forecast. Upstream weather provider failed. This is not caused by your input. Retry once; if it fails again, tell the user the service is having problems."}],
 "isError":true}
```

Raw tracebacks, internal hostnames and API keys are never included. Full details go to the server log on stderr.

---

## d. Prompt Context & Parameter Extraction

This section is the AI equivalent of the Module 4 **Form Handling** section. There, HTML
inputs collected and checked values before a `fetch` POST. Here, **prompts** collect the
values in conversation, and **tool schemas plus validation** check them before the REST call.

| Web form (Module 4) | MCP equivalent |
|---|---|
| Form labels and placeholders | Prompt text and parameter `description`s |
| `required`, `min`, `max`, `maxlength` attributes | Pydantic `Field(ge=…, le=…, max_length=…)` in the JSON Schema |
| Inline error message beside a field | `isError: true` result with a message saying how to fix the input |
| `JSON.stringify(formData)` → POST | Validated tool arguments → `httpx.post(json=…)` |

### How `@prompt` definitions elicit parameters

- **State the required inputs up front.** For example, `save-favorite` says a favorite
  needs a place name, coordinates (from `search_location`) and an optional note of up to
  200 characters.
- **Pull values out of free text.** The prompt tells the model to extract the *place*
  ("my office in Boston" → `Boston`), the *timing* ("tomorrow morning" → `days=2`, focus
  on the morning) and the *units* ("in Fahrenheit" → `imperial`). When a value is missing
  or unclear, the model must ask a follow-up question instead of guessing, for example:
  "Springfield in Illinois or in Massachusetts?"
- **Confirm before writing.** `save-favorite` tells the model to repeat the values back
  ("Save *Boston, MA (42.36, −71.06)* with note *Office*?") and to call `create_favorite`
  only after the user agrees.
- **Fix the output format,** for example "3 bullets + 1 tip", so answers stay consistent.

```python
@mcp.prompt(name="save-favorite")
def save_favorite(place: str = "", note: str = "") -> str:
    return (
        "Help me save a favorite location. Required: a place name. Optional: a note (max 200 chars).\n"
        f"Place given: '{place or 'not provided'}'. Note given: '{note or 'none'}'.\n"
        "1. If no place is given, ask me for one.\n"
        "2. Call search_location; if more than one match, ask me to choose.\n"
        "3. Show me the name, coordinates and note and ask me to confirm.\n"
        "4. Only after I confirm, call create_favorite with those exact values."
    )
```

### Validation logic in `@tool` definitions

1. **Schema level (automatic).** Type hints and `Field` constraints reject wrong types,
   values out of range (`lat=200`, `days=14`), strings that are too long and unknown enum
   values (`units="kelvin"`). The model gets `isError: true` and a message naming the field
   and the rule, for example: *"days: Input should be less than or equal to 7."*
2. **Business rules (in the function body).** Checks a schema cannot express, such as
   rejecting a blank `name` after trimming or a note that contains only whitespace, raise
   `ToolError` with a corrective hint: *"name must not be empty. Use the place name returned by search_location."*
3. **Downstream rules.** A 400, 404 or 409 from the REST API is turned into a message
   explaining how to fix the call (see section c).

Each message says **what** was wrong, **which** argument, and **what to do next**. The model
can then fix the call and retry on its own, or ask the user.

### Resource safety: separation of concerns

- **Prompts only request information.** A `@prompt` function returns message text. It
  never makes an HTTP call and never changes data. Even `save-favorite` only *tells* the
  model which tool to call after the user confirms.
- **Resources only read.** Every `@resource` maps to a GET. No resource URI triggers a write.
- **Only tools change state, and only clearly labelled ones.** Retrieval tools send GET
  and are marked `readOnlyHint: true`. Only `create_favorite` (POST), `update_favorite`
  (PUT) and `delete_favorite` (DELETE) change data. They are marked
  `readOnlyHint: false`, and `delete_favorite` is also marked `destructiveHint: true`, so
  the host asks the user for confirmation before running them.
- **One tool, one HTTP method.** No tool combines a read with a hidden write, which keeps
  every action easy to audit.
- **The server only talks to the REST API.** It calls only `SKYNOTES_API_URL`, never a URL
  supplied by the model, which prevents server-side request forgery.
- **Stored text is data, not instructions.** Favorite notes are returned as data, and
  prompts tell the model not to follow instructions found inside them.

---

## e. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Language | **Python 3.11+** | Same language as the Flask REST API |
| MCP framework | **MCP Python SDK** (`mcp` package, `FastMCP` class) | `@mcp.tool()`, `@mcp.resource()`, `@mcp.prompt()` decorators, JSON-RPC handling, schema generation. The standalone `fastmcp` package is a compatible alternative. |
| Server runtime | FastMCP's built-in runner, using **stdio** locally and **streamable-http** (Uvicorn/Starlette under the hood) when hosted | Starts the server and transport |
| HTTP client | **httpx** (`AsyncClient`) | Async GET/POST/PUT/DELETE calls to the REST API |
| Validation and models | **Pydantic v2** | Input schemas, output models, error messages |
| Configuration | **python-dotenv**, environment variables | `SKYNOTES_API_URL`, `SKYNOTES_API_KEY`, `HTTP_TIMEOUT` |
| Underlying REST API | **Flask** (Module 4), calling **Open-Meteo** | Source of all data |
| Package and env management | **uv** (or `pip` + `venv`) | Reproducible environment |
| Testing | **pytest**, **pytest-asyncio**, **respx** (mocks httpx), **MCP Inspector** (`npx @modelcontextprotocol/inspector`) | Unit, integration and interactive tests |
| Host for end-to-end tests | **Claude Desktop** (or any MCP-compatible client) | Real model calling the tools |
| Deployment (optional) | **Docker** + a cloud host (e.g. Render), HTTPS | Running the streamable-http server remotely |

---

## f. Implementation Steps

1. **Project setup and environment configuration**
   - Create the `mcp-server-planning` repository, add a Python `.gitignore` and this document.
   - `uv init skynotes-mcp` then `uv add "mcp[cli]" httpx pydantic python-dotenv`, and add the dev dependencies `pytest pytest-asyncio respx`.
   - Add `.env.example` (`SKYNOTES_API_URL=http://localhost:5000`) and keep `.env` out of Git.
   - Extend the Flask API with the `POST`, `PUT` and `DELETE` routes for `/api/favorites` from section a, and check them with `curl`.
2. **Implement `@tool` decorators for the main retrieval functions**
   - Write the shared `lifespan` HTTP client and the `call_api()` error mapper.
   - Write `search_location`, `get_current_weather`, `get_forecast`, `list_favorites` and `get_favorite` with Pydantic schemas and docstrings.
   - Then write the write tools `create_favorite`, `update_favorite` and `delete_favorite`, with annotations.
3. **Define `@resource` decorators for caching or streaming static data**
   - `skynotes://weather-codes` (loaded once), `skynotes://status`, `skynotes://favorites`, and the templates `skynotes://favorites/{favorite_id}` and `skynotes://forecast/{lat}/{lon}`.
   - Send `resources/updated` notifications after writes.
4. **Create `@prompt` templates for user interaction**
   - `weather-checkin`, `plan-outdoor-activity`, `save-favorite` and `compare-favorites`, each with argument descriptions.
5. **Integration testing with an MCP test client**
   - **Unit tests:** use `respx` to fake REST responses (200, 400, 404, 409, 500, timeout) and check each tool's result and `isError` message.
   - **Contract tests:** connect a `ClientSession` from the SDK over stdio, call `list_tools()`, `list_resources()` and `list_prompts()`, and check the names and schemas.
   - **Integration:** run the Flask API locally and call every tool for real.
   - **Interactive:** run `npx @modelcontextprotocol/inspector uv run python -m skynotes_mcp.server` and try every tool, resource and prompt by hand.
   - **End-to-end:** register the server in Claude Desktop and run these acceptance questions:
     1. "What's the weather in Paris right now?" → `search_location`, `get_current_weather`
     2. "Will it rain in Seattle this weekend?" → `get_forecast`
     3. "Save Denver as a favorite with the note 'ski trip'." → `save-favorite` flow, `create_favorite` (after confirmation)
     4. "Change the Denver note to 'ski trip – January'." → `update_favorite`
     5. "Delete Denver from my favorites." → `delete_favorite` (host asks for confirmation)
     6. Stop the Flask API and ask again → a readable "service unavailable" message, no crash
6. **Final review and documentation of the server contract**
   - Write a README listing every tool (schema and return type), resource URI and prompt, with example JSON-RPC calls.
   - Document the Claude Desktop configuration and environment variables.
   - Tag release `v1.0` and submit the repository URL.

### Deployment plan

**Local (stdio):** add the server to the Claude Desktop configuration:

```json
{
  "mcpServers": {
    "skynotes-weather": {
      "command": "uv",
      "args": ["run", "python", "-m", "skynotes_mcp.server"],
      "env": { "SKYNOTES_API_URL": "http://localhost:5000" }
    }
  }
}
```

**Remote (streamable-http, optional):** run `mcp.run(transport="streamable-http")` in a
Docker container behind HTTPS. Require a bearer token (OAuth 2.1 for a public deployment),
check the `Origin` header and limit request rates. Clients connect to `https://<host>/mcp`.

### Planned repository layout

```
mcp-server-planning/
├── mcp-server-planning.md        ← this document
├── README.md
├── pyproject.toml
├── .env.example
├── src/skynotes_mcp/
│   ├── server.py                 FastMCP instance, lifespan, entry point
│   ├── api_client.py             call_api() + error mapping
│   ├── tools.py                  @mcp.tool() functions
│   ├── resources.py              @mcp.resource() functions
│   ├── prompts.py                @mcp.prompt() functions
│   └── models.py                 Pydantic models
└── tests/
    ├── test_tools.py
    ├── test_errors.py
    └── test_contract.py
```

---

## Summary

SkyNotes extends its Module 4 REST API to full CRUD on `/api/favorites` and adds an MCP
server with **8 tools, 5 resources (2 of them templates) and 4 prompts**. The server talks
JSON-RPC 2.0 over stdio locally and streamable HTTP when hosted. It validates every input
before calling the REST API with async `httpx`, keeps each tool call stateless, and turns
REST errors (including HTTP 500) into clear messages the model can act on. Prompts only
ask for information, resources only read, and only clearly labelled tools change data.
