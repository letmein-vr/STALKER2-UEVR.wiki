# UEVR MCP Usage Guide

## Overview

The UEVR MCP system exposes the game's Unreal Engine state at runtime via a local HTTP API.
**Never use the browser to call MCP. Always call the HTTP API directly** using PowerShell
`Invoke-RestMethod` / `Invoke-WebRequest`, or the `read_url_content` tool for GET requests.

---

## Architecture

```
Agent (PowerShell / read_url_content)
        │
        │  plain HTTP  (localhost:8899)
        ▼
UEVR Plugin HTTP Server   ←── running inside the game process
        │
        │  UE reflection API
        ▼
Unreal Engine game state
```

The dotnet `UevrMcpServer.dll` is a middleman for the MCP protocol (used by Antigravity's MCP
tool calls). However, the HTTP API at `localhost:8899` is directly accessible and is the
**fastest and most reliable** way for an agent to query the game.

---

## Step-by-Step: Confirming MCP is Active

```powershell
# GET /api/status — always try this first
Invoke-RestMethod -Uri "http://localhost:8899/api/status" -Method GET
```

Expected response:
```json
{
  "hmd_active": true,
  "queue_depth": 0,
  "runtime_ready": true,
  "tick_count": 16791,
  "uptime_seconds": 561,
  "vr_runtime": "OpenXR"
}
```

`runtime_ready: true` = UEVR plugin loaded and game is running.

Alternatively via `read_url_content`:
```
read_url_content("http://localhost:8899/api/status")
→ save path returned, then view_file to read result
```

---

## Step-by-Step: Finding the Player Controller and Pawn

```powershell
# GET /api/player — returns controller + pawn addresses and class names
Invoke-RestMethod -Uri "http://localhost:8899/api/player" -Method GET
```

Response:
```json
{
  "controller": { "address": "0x1E0A84DF340", "class": "BP_Stalker2PlayerContoller_C" },
  "pawn":       { "address": "0x1E0EA1213C0", "class": "BP_Stalker2Character_C" }
}
```

Internally the plugin calls `uevr.api:get_player_controller(0)` and `uevr.api:get_local_pawn(0)`
on the game thread and returns their live addresses.

> [!WARNING]
> Object addresses are **volatile** — they change on level load and garbage collection.
> Always re-fetch `/api/player` at the start of each session or after a level change.

---

## Executing Lua in the Game Process

```powershell
$body = '{"code": "return uevr.api:get_local_pawn():get_full_name()"}'
Invoke-RestMethod -Uri "http://localhost:8899/api/lua/exec" `
    -Method POST -Body $body -ContentType "application/json"
```

Response:
```json
{
  "success": true,
  "result": "BP_Stalker2Character_C /Game/_Stalker_2/maps/...",
  "output": [],
  "execTime_ms": 3.24
}
```

> [!TIP]
> The Lua state **persists between calls** — globals, functions, and frame callbacks survive.
> Use `print()` to capture output into the `output` array.

### Multiline Lua (PowerShell heredoc)

```powershell
$body = @{
    code = @"
local pawn = uevr.api:get_local_pawn()
local addr = string.format("0x%X", pawn:get_address())
local cls  = pawn:get_class():get_fname():to_string()
return addr .. " | " .. cls
"@
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:8899/api/lua/exec" `
    -Method POST -Body $body -ContentType "application/json"
```

---

## Key HTTP Endpoints

| Method | Path | Tool equivalent | Description |
|--------|------|----------------|-------------|
| `GET`  | `/api/status` | `uevr_get_status` | Plugin health, VR runtime, uptime |
| `GET`  | `/api/player` | `uevr_get_player` | Player controller + pawn addresses |
| `POST` | `/api/lua/exec` | `uevr_lua_exec` | Execute Lua in game process |
| `GET`  | `/api/explorer/summary?address=0x...` | `uevr_summary` | Compact field overview of any object |
| `GET`  | `/api/explorer/object?address=0x...` | `uevr_inspect_object` | Full field + method list |
| `GET`  | `/api/explorer/field?address=0x...&fieldName=X` | `uevr_read_field` | Read single field |
| `POST` | `/api/explorer/field` | `uevr_write_field` | Write single field |
| `GET`  | `/api/explorer/search?query=X` | `uevr_search_objects` | Search GUObjectArray by name |
| `GET`  | `/api/explorer/classes?query=X` | `uevr_search_classes` | Search UClass objects |
| `GET`  | `/api/explorer/singletons` | `uevr_get_singletons` | GameEngine, World, GameMode, etc. |
| `POST` | `/api/explorer/chain` | `uevr_chain` | Multi-step object graph traversal |
| `GET`  | `/api/console/cvar?name=X` | `uevr_get_cvar` | Read a console variable |
| `POST` | `/api/console/command` | `uevr_exec_command` | Run a UE console command |
| `GET`  | `/api/vr/status` | `uevr_vr_status` | VR runtime, HMD, controllers |
| `GET`  | `/api/vr/settings` | `uevr_vr_settings` | UEVR mod settings |
| `POST` | `/api/watch/snapshot` | `uevr_snapshot` | Snapshot all fields on an object |
| `POST` | `/api/watch/diff` | `uevr_diff` | Diff snapshot vs current state |
| `GET`  | `/api/screenshot` | `uevr_screenshot` | D3D backbuffer screenshot (base64 JPEG) |

Full source: [Tools.cs](file:///C:/Users/xaero/.gemini/antigravity-ide/scratch/uevr-mcp-1.1.0/mcp-server/Tools.cs)
Full agent guide: [AGENT.md](file:///C:/Users/xaero/.gemini/antigravity-ide/scratch/uevr-mcp-1.1.0/AGENT.md)

---

## Typical Exploration Flow

```
1. GET /api/status                          → confirm MCP active
2. GET /api/player                          → get pawn address
3. GET /api/explorer/summary?address=0x...  → quick field scan of pawn
4. GET /api/explorer/field?...&fieldName=X  → drill into specific field
5. POST /api/lua/exec  { code: "..." }      → custom logic / calculations
6. POST /api/watch/snapshot { address }     → take baseline snapshot
   ... trigger in-game action ...
7. POST /api/watch/diff { snapshotId }      → see what changed
```

---

## Rules

> [!IMPORTANT]
> - **Never use the browser** to call MCP — always use PowerShell `Invoke-RestMethod` or `read_url_content`
> - **Never use the dotnet MCP server** as an intermediary when direct HTTP works
> - Always check `/api/status` first to confirm the game is running
> - Re-fetch `/api/player` each session — pawn addresses change on level load
> - Use `POST /api/lua/exec` for anything requiring game-thread logic or multi-step traversal
