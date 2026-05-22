# ContextForge — Claude Code Bootstrap Guide

> Drop this file as `CLAUDE.md` in the root of your repo.  
> Claude Code reads it automatically on every session.

---

## What is ContextForge?

ContextForge is an open-source CLI + Python library that points at any GitHub repo (or local codebase) and auto-generates a production-ready **MCP (Model Context Protocol) server** in seconds.

It uses static analysis (Tree-sitter AST parsing) + an LLM pass to infer the right tools, resource schemas, and input validators — then scaffolds a fully typed, security-hardened MCP server with zero manual wiring.

**Tagline:** "Point it at a repo. Get a working MCP server in 60 seconds."

---

## Repo structure (target)

```
contextforge/
├── contextforge/
│   ├── __init__.py
│   ├── cli.py                  # Typer CLI entry point
│   ├── analyzer/
│   │   ├── __init__.py
│   │   ├── ast_parser.py       # Tree-sitter based code analysis
│   │   ├── endpoint_extractor.py  # FastAPI / Flask route extraction
│   │   ├── schema_inferrer.py  # Pydantic model / type inference
│   │   └── repo_loader.py      # GitHub URL + local path loader
│   ├── generator/
│   │   ├── __init__.py
│   │   ├── mcp_builder.py      # MCP server scaffold builder
│   │   ├── tool_synthesizer.py # LLM-assisted tool description generator
│   │   ├── security_layer.py   # Auto input validation + rate limit injection
│   │   └── templates/
│   │       ├── server.py.jinja
│   │       ├── tool.py.jinja
│   │       └── pyproject.toml.jinja
│   ├── llm/
│   │   ├── __init__.py
│   │   └── claude_client.py    # Anthropic SDK wrapper
│   └── utils/
│       ├── __init__.py
│       ├── file_utils.py
│       └── logger.py
├── tests/
│   ├── fixtures/               # Sample repos / codebases for testing
│   ├── test_ast_parser.py
│   ├── test_mcp_builder.py
│   └── test_security_layer.py
├── examples/
│   ├── fastapi_example/        # Sample FastAPI app to generate MCP from
│   └── generated_output/       # What ContextForge produces
├── docs/
│   └── how-it-works.md
├── CLAUDE.md                   # This file
├── README.md
├── pyproject.toml
└── .env.example
```

---

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| CLI | Typer | Fast, typed, auto-generates `--help` |
| AST parsing | Tree-sitter (Python grammar) | Language-agnostic, production-grade |
| LLM | Anthropic Claude API (claude-sonnet-4-20250514) | Tool description synthesis |
| MCP | `mcp` Python SDK (official) | Protocol compliance |
| Templating | Jinja2 | Clean server scaffold output |
| Validation | Pydantic v2 | Input schema generation |
| Testing | pytest | Standard |
| Packaging | uv + pyproject.toml | Modern Python packaging |

---

## Core abstractions

### `RepoLoader`
Accepts a GitHub URL or local path. Clones/reads the target codebase into an in-memory file tree.

### `ASTParser`
Runs Tree-sitter over Python files. Extracts: function signatures, decorators, docstrings, type annotations, FastAPI route metadata (`@app.get`, `@router.post`, etc.).

### `SchemaInferrer`
Converts extracted type annotations and Pydantic models into JSON Schema. Handles Optional, Union, List, nested models.

### `ToolSynthesizer`
Takes extracted function metadata and calls Claude API to write a clean, accurate tool `description` field for each MCP tool. Falls back to docstring if present.

### `SecurityLayer`
The differentiator. For every generated tool it injects:
- Input type validation (from inferred schema)
- Rate limiting decorator (token bucket, configurable)
- Scope constraints (read-only vs write operations detected via static analysis)
- Dangerous pattern flagging (shell commands, file writes, SQL without parameterization)

### `MCPBuilder`
Combines all the above into a fully typed MCP server using the official `mcp` SDK. Renders Jinja2 templates and writes output to `./contextforge_output/`.

---

## Environment variables

```
ANTHROPIC_API_KEY=sk-ant-...
GITHUB_TOKEN=ghp_...          # Optional, for private repos / higher rate limits
CONTEXTFORGE_LOG_LEVEL=INFO
```

---

## CLI interface (target UX)

```bash
# From a GitHub URL
contextforge generate https://github.com/user/some-fastapi-app

# From a local path
contextforge generate ./my-local-project

# With options
contextforge generate ./my-project \
  --output ./my-mcp-server \
  --include-security \
  --model claude-sonnet-4-20250514

# Preview without writing files
contextforge generate ./my-project --dry-run

# Reverse: parse an existing MCP server back to a summary
contextforge inspect ./my-mcp-server
```

---

## Coding conventions

- All modules use **absolute imports** (`from contextforge.analyzer import ...`)
- Type annotations on every function signature — no bare `Any` without a comment
- Pydantic models for all inter-module data transfer (no raw dicts)
- Errors raise custom exceptions defined in `contextforge/exceptions.py`
- Every public function has a one-line docstring minimum
- Logging via `structlog` — structured JSON in production, pretty in dev
- No `print()` outside of `cli.py`

---

## Key data models

```python
# The core pipeline passes these between stages

class ParsedFunction(BaseModel):
    name: str
    module: str
    file_path: str
    signature: str
    docstring: str | None
    parameters: list[Parameter]
    return_type: str | None
    decorators: list[str]
    is_route: bool
    http_method: str | None   # GET, POST, etc. if is_route
    route_path: str | None

class MCPTool(BaseModel):
    name: str
    description: str           # LLM-synthesized or from docstring
    input_schema: dict         # JSON Schema
    security_config: SecurityConfig
    source_function: ParsedFunction

class SecurityConfig(BaseModel):
    rate_limit_per_minute: int
    allowed_scopes: list[str]
    requires_auth: bool
    flagged_patterns: list[str]
    is_read_only: bool
```

---

# Prompt sequence — use these in order with Claude Code

Run each prompt as a separate Claude Code session or as sequential messages.  
Complete and verify each step before moving to the next.

---

## Phase 1 — Project scaffold

### Prompt 1.1 — Init project structure

```
Set up the ContextForge Python project from scratch.

Create the full directory structure listed in the CLAUDE.md repo structure section.
Then:
1. Create pyproject.toml using uv with these dependencies:
   - typer[all]>=0.12
   - anthropic>=0.40
   - tree-sitter>=0.23
   - tree-sitter-python>=0.23
   - mcp>=1.0
   - jinja2>=3.1
   - pydantic>=2.7
   - structlog>=24.0
   - httpx>=0.27
   - gitpython>=3.1
   dev dependencies: pytest, pytest-asyncio, ruff, mypy

2. Create .env.example with the variables listed in CLAUDE.md
3. Create a contextforge/__init__.py that exposes __version__ = "0.1.0"
4. Create contextforge/exceptions.py with base exception classes:
   - ContextForgeError (base)
   - RepoLoadError
   - ParseError
   - GenerationError
   - LLMError

Do not write any logic yet — just structure, config, and exception stubs.
```

---

### Prompt 1.2 — Logger and utils

```
Implement contextforge/utils/logger.py and contextforge/utils/file_utils.py.

logger.py:
- Use structlog
- get_logger(name) factory function
- Pretty console output when LOG_LEVEL != "JSON", structured JSON otherwise
- Reads CONTEXTFORGE_LOG_LEVEL from env, defaults to INFO

file_utils.py:
- read_python_files(root_dir: Path) -> list[tuple[Path, str]]
  Recursively finds all .py files, skips __pycache__, .venv, node_modules, .git
- is_likely_test_file(path: Path) -> bool
  Returns True if path contains /tests/, /test_, _test.py patterns
- safe_write(path: Path, content: str) -> None
  Creates parent dirs, writes atomically (write to .tmp then rename)

Write tests in tests/test_utils.py covering the edge cases.
```

---

## Phase 2 — Analyzer pipeline

### Prompt 2.1 — Repo loader

```
Implement contextforge/analyzer/repo_loader.py.

Class: RepoLoader
Methods:
- load(source: str) -> LoadedRepo
  - If source starts with https://github.com: clone to a temp dir using GitPython,
    return the local path wrapped in LoadedRepo
  - If source is a local path: validate it exists and is a directory
  - Raise RepoLoadError with a helpful message on failure

Dataclass LoadedRepo:
  - root: Path
  - source: str (original input)
  - is_temp: bool (True if we cloned it, so we know to clean up)
  - python_files: list[tuple[Path, str]] (populated via file_utils.read_python_files)

Add a __del__ or context manager cleanup that removes temp clone dirs.

Write tests using a small fixture repo in tests/fixtures/simple_fastapi_app/
(create the fixture too — a minimal FastAPI app with 3 routes).
```

---

### Prompt 2.2 — AST parser

```
Implement contextforge/analyzer/ast_parser.py using Tree-sitter.

Class: ASTParser
Method: parse_file(file_path: Path, source_code: str) -> list[ParsedFunction]

For each Python function definition found:
- Extract: name, full signature string, docstring (first string literal in body),
  all decorator names, parameter names + type annotations, return type annotation
- Detect FastAPI routes: if decorators contain patterns like @app.get, @router.post,
  @app.{method}, extract the HTTP method and route path string
- Set is_route=True and populate http_method, route_path for route functions
- Skip private functions (name starts with _) unless they are route handlers
- Skip functions inside class bodies for now (future enhancement)

Use the ParsedFunction model from CLAUDE.md exactly.

Important: use tree-sitter's Python grammar, not the stdlib ast module.
The grammar package is tree-sitter-python.

Write thorough tests in tests/test_ast_parser.py using the fixture FastAPI app.
Test: normal function, function with type hints, FastAPI GET route, POST route with body,
function with no docstring, async function.
```

---

### Prompt 2.3 — Schema inferrer

```
Implement contextforge/analyzer/schema_inferrer.py.

Class: SchemaInferrer
Method: infer_schema(func: ParsedFunction) -> dict  (returns JSON Schema object)

Logic:
- Build a JSON Schema "properties" object from func.parameters
- Map Python type annotations to JSON Schema types:
  str -> "string", int -> "integer", float -> "number", bool -> "boolean",
  list[X] -> {"type": "array", "items": <schema for X>},
  dict -> {"type": "object"},
  Optional[X] -> same as X but not in "required",
  Any or missing annotation -> {"type": "string"} with a comment flag
- "required" array = all params without Optional and without a default value
- Top-level schema: {"type": "object", "properties": {...}, "required": [...]}

Do not use any LLM here — this is pure static inference.

Write tests covering: all primitive types, Optional params, list params,
a function with no type hints (should degrade gracefully, not crash).
```

---

## Phase 3 — LLM layer

### Prompt 3.1 — Claude client

```
Implement contextforge/llm/claude_client.py.

Class: ClaudeClient
Constructor: takes model: str = "claude-sonnet-4-20250514", max_tokens: int = 1000
Reads ANTHROPIC_API_KEY from environment, raises LLMError if missing.

Methods:
- synthesize_tool_description(func: ParsedFunction) -> str
  Calls Claude with a focused prompt asking it to write a clear, concise MCP tool
  description (1-3 sentences) for the given function.
  The prompt should include: function name, signature, docstring if present,
  and what the function appears to do based on its route path and parameters.
  Returns the description string. Falls back to func.docstring if LLM call fails.

- batch_synthesize(functions: list[ParsedFunction], concurrency: int = 5) -> dict[str, str]
  Runs synthesize_tool_description concurrently using asyncio.gather with semaphore.
  Returns {function_name: description} mapping.

Use the official anthropic Python SDK (not httpx directly).
Add retry logic: 3 attempts with exponential backoff on rate limit errors.
```

---

## Phase 4 — Security layer

### Prompt 4.1 — Security analysis

```
Implement contextforge/generator/security_layer.py.

Class: SecurityAnalyzer
Method: analyze(func: ParsedFunction, source_code: str) -> SecurityConfig

Rules to implement:
1. is_read_only detection:
   - True if HTTP method is GET or HEAD, or if function name contains
     read/get/fetch/list/search/find patterns and no write patterns (create/update/delete/write/post/put/patch)
   - False otherwise

2. rate_limit_per_minute:
   - Read-only endpoints: 60
   - Write endpoints: 20
   - Functions with "admin" or "internal" in name or route: 5

3. requires_auth:
   - True if function has a parameter annotated with a type containing
     "token", "auth", "user", "current_user", "api_key" (case-insensitive)
   - True if route path contains "/admin/" or "/internal/"

4. flagged_patterns detection (scan raw source_code of the function body):
   - Shell injection risk: "subprocess", "os.system", "shell=True"
   - Unsafe eval: "eval(", "exec("
   - Unparam SQL: raw string with "SELECT" or "INSERT" but no "?" or "%s" or ":"
   - Unrestricted file write: "open(" with mode "w" or "wb" without path validation

5. allowed_scopes:
   - ["read"] for read-only, ["read", "write"] for write operations,
     ["admin"] added if admin patterns detected

Use the SecurityConfig model from CLAUDE.md.
Write tests for each detection rule with positive and negative cases.
```

---

## Phase 5 — MCP builder and templates

### Prompt 5.1 — Jinja2 templates

```
Create the three Jinja2 templates in contextforge/generator/templates/.

1. server.py.jinja
Generate a complete, runnable MCP server Python file using the official `mcp` SDK.
Template variables: server_name, server_version, tools (list of MCPTool dicts)
The generated file should:
- Import and instantiate mcp.Server
- Register each tool with @server.call_tool and @server.list_tools
- Include a main() with mcp.run()
- Add the security decorators as inline functions at the top of the file
- Be importable and runnable with `python server.py`

2. tool.py.jinja
A fragment template for a single tool handler function.
Variables: tool_name, tool_description, input_schema, security_config, is_async
Generates the @server.call_tool handler with input validation and rate limiting applied.

3. pyproject.toml.jinja
A pyproject.toml for the generated MCP server.
Variables: server_name, server_version
Dependencies: mcp>=1.0, pydantic>=2.7, plus any extras passed in.

Make the generated code clean, well-commented, and idiomatic — someone should
be able to read it and learn from it, not just run it.
```

---

### Prompt 5.2 — MCP builder (core pipeline)

```
Implement contextforge/generator/mcp_builder.py — this ties the whole pipeline together.

Class: MCPBuilder
Constructor: takes output_dir: Path, claude_client: ClaudeClient

Method: build(repo: LoadedRepo) -> BuildResult (dataclass with output_path, tools_generated, warnings)

Full pipeline:
1. For each python file in repo.python_files:
   a. Run ASTParser.parse_file() to get list[ParsedFunction]
   b. Filter: keep only functions that are routes (is_route=True) OR
      are public, have type annotations, and look like useful API functions
      (exclude __init__, setup functions, test functions)

2. For each kept function:
   a. Run SchemaInferrer.infer_schema() -> input_schema
   b. Run SecurityAnalyzer.analyze() -> security_config
   c. Add to batch for ClaudeClient.batch_synthesize()

3. Run batch_synthesize for all functions at once

4. Construct MCPTool objects for each function

5. Render server.py.jinja and pyproject.toml.jinja with all tools

6. Write output to output_dir using file_utils.safe_write

7. Return BuildResult with stats

Log progress at each stage using structlog.
Raise GenerationError with context if any stage fails.
Write an integration test using the fixture FastAPI app end-to-end.
```

---

## Phase 6 — CLI

### Prompt 6.1 — CLI entry point

```
Implement contextforge/cli.py using Typer.

Commands:

1. generate
   contextforge generate <source> [--output PATH] [--dry-run] [--no-security] [--model MODEL]
   - source: GitHub URL or local path (required positional)
   - --output: output directory, default ./contextforge_output
   - --dry-run: print what would be generated, write nothing
   - --no-security: skip SecurityLayer injection
   - --model: Claude model string, default claude-sonnet-4-20250514
   
   Flow: RepoLoader.load() -> MCPBuilder.build() -> print summary table
   On success: print a styled success box showing:
     - Number of tools generated
     - Output path
     - Any security warnings
     - Command to run the generated server: `python <output>/server.py`

2. inspect
   contextforge inspect <mcp_server_path>
   - Reads an existing MCP server.py and prints a summary of its tools,
     schemas, and security config in a readable table

3. version
   contextforge version
   - Prints contextforge version

Use typer.echo and rich for styled output (rich is a typer[all] dependency).
Add a --help with examples for the generate command.

Make sure the CLI is registered in pyproject.toml as a script entry point:
[project.scripts]
contextforge = "contextforge.cli:app"
```

---

## Phase 7 — README and examples

### Prompt 7.1 — README

```
Write the README.md for ContextForge.

Structure:
1. Hero section: name, one-line tagline, badges (Python version, license, PyPI)
2. A short demo block showing the CLI input and the generated output structure
   (use a code block — make it concrete and impressive)
3. Installation: pip install contextforge and uv add contextforge
4. Quick start: 3 steps (set API key, run generate, run the server)
5. How it works: 4-step pipeline diagram in ASCII or a simple table
6. Features list: bullet points, lead with the security layer as the differentiator
7. Configuration: table of all env vars and CLI flags
8. Contributing: brief section linking to CONTRIBUTING.md (stub is fine)
9. License: MIT

Tone: confident and direct. Written for a senior developer audience.
No fluff. The README should make someone want to try it in the first 30 seconds.
The demo block is the most important part — make it genuinely impressive.
```

---

### Prompt 7.2 — Example fixture and generated output

```
Create a complete example in examples/.

1. examples/fastapi_example/main.py
   A realistic FastAPI app with 6 routes:
   - GET /items (list items, returns list)
   - GET /items/{item_id} (get single item)
   - POST /items (create item, requires auth token header)
   - PUT /items/{item_id} (update item, requires auth)
   - DELETE /items/{item_id} (delete item, requires auth, admin route)
   - GET /search?q=... (search items, public)
   
   Use realistic Pydantic models (Item, ItemCreate, ItemUpdate).
   Include docstrings. This is what someone would throw at ContextForge.

2. Run ContextForge against this example and commit the output to
   examples/generated_output/ — this is the "wow, it actually works" proof.

3. Add a examples/README.md explaining what the example shows
   and how the security layer handled the admin DELETE route differently.
```

---

## Phase 8 — Polish and launch prep

### Prompt 8.1 — Test coverage and CI

```
Set up CI and improve test coverage.

1. Create .github/workflows/ci.yml:
   - Triggers: push to main, all PRs
   - Jobs: lint (ruff), typecheck (mypy), test (pytest with coverage)
   - Python version: 3.11 and 3.12
   - Cache uv dependencies

2. Add a pytest.ini or pyproject.toml [tool.pytest.ini_options] section:
   - asyncio_mode = "auto"
   - testpaths = ["tests"]
   - Coverage: 80% minimum threshold

3. Review all existing tests and add missing cases for:
   - RepoLoader with an invalid GitHub URL
   - ASTParser with a file that has syntax errors (should not crash, should warn)
   - SecurityLayer flagging subprocess.run(shell=True)
   - MCPBuilder with a repo that has zero extractable functions (graceful empty output)

4. Add a conftest.py with shared fixtures: temp_dir, sample_fastapi_source,
   mock_claude_client (so tests don't hit the real API)
```

---

### Prompt 8.2 — Demo GIF prep

```
Create a demo script at scripts/demo.sh that:
1. Sets up a clean temp directory
2. Copies examples/fastapi_example into it
3. Runs contextforge generate with --dry-run first (shows what would happen)
4. Runs the full generate command
5. Shows the generated server.py with bat or cat
6. Runs the generated server briefly and exits

This script should be runnable in a terminal recording tool (like vhs or asciinema)
to produce the demo GIF for the README.

Also create scripts/vhs_demo.tape (VHS config file) that records the demo script
with a clean terminal theme suitable for a GitHub README.

The demo is the single most important marketing asset for star growth.
Make it tight — under 45 seconds total.
```

---

## Reference: MCP SDK patterns

When generating MCP servers, use these patterns from the official SDK:

```python
from mcp.server import Server
from mcp.server.models import InitializationOptions
import mcp.types as types

app = Server("server-name")

@app.list_tools()
async def handle_list_tools() -> list[types.Tool]:
    return [
        types.Tool(
            name="tool_name",
            description="What this tool does",
            inputSchema={
                "type": "object",
                "properties": {
                    "param": {"type": "string", "description": "..."}
                },
                "required": ["param"]
            }
        )
    ]

@app.call_tool()
async def handle_call_tool(name: str, arguments: dict) -> list[types.TextContent]:
    if name == "tool_name":
        result = do_something(arguments["param"])
        return [types.TextContent(type="text", text=str(result))]
    raise ValueError(f"Unknown tool: {name}")
```

---

## Session notes (update as you build)

Use this section to track decisions, blockers, and deviations from the plan.

```
[ ] Phase 1 complete
[ ] Phase 2 complete
[ ] Phase 3 complete
[ ] Phase 4 complete
[ ] Phase 5 complete
[ ] Phase 6 complete
[ ] Phase 7 complete
[ ] Phase 8 complete

Notes:
-
```
