# Discovery System

This document details the Discovery system responsible for tracking which rooms (game areas) the player has visited.

## Purpose
The Discovery system gates progression features such as:
- Teleporter destination availability.
- Terminal `travel <RoomName>` transitions.
- (Future) Minimap reveal, fast‑travel unlocks.

## Core Class
`com.csse3200.game.services.DiscoveryService`

### Normalisation
All area names are normalised before storage:
```
"Main Hall"  -> "mainhall"
" Research " -> "research"
"SERVER"     -> "server"
```
Normalisation rule: remove spaces, lower‑case (`Locale.ROOT`). Use `DiscoveryService.normalize(name)` anywhere you manually work with keys.

### API
| Method | Description |
|--------|-------------|
| `discover(String areaName)` | Marks an area as visited (idempotent). |
| `isDiscovered(String areaName)` | True if area normalised key is present. |
| `getDiscovered()` | Unmodifiable `Set<String>` of all discovered keys. |
| `clear()` | Wipes progress (used for new game / reset). |
| `static normalize(String)` | Normalises arbitrary display names to keys. |

### Registration
During game bootstrap register once:
```java
ServiceLocator.registerDiscoveryService(new DiscoveryService());
```

### Marking Discovery
Each concrete `GameArea` should call:
```java
var ds = ServiceLocator.getDiscoveryService();
if (ds != null) ds.discover(this.toString());
```
Do this inside `create()` (after the area name is final and before any teleporter UI is opened).

### Naming Consistency
`GameArea.toString()` (or a dedicated `getName()` if present) MUST match the display intent (e.g. "Server", "Research") so that `travel Research` and teleporter buttons align. Avoid spaces in the canonical display string if you want 1:1 with key; or rely on normaliser to strip them.

### Interaction With Other Systems
| System | Usage |
|--------|-------|
| Teleporter | Lists only discovered destinations from `getDiscovered()`. |
| `TravelCommand` | Requires target area be discovered before transition (progression aware). |

### Testing
Current tests: `DiscoveryServiceTest` (normalisation, add/query).

### Troubleshooting
| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Teleporter list empty | Area discovery not called | Ensure each `GameArea.create()` calls `discover`. |
| `travel Research` fails | Name mismatch | Log normalised sets; adjust `toString()` or call with correct display name. |
| Duplicate / unexpected key | Input had trailing spaces or mixed case | Use `normalize()` consistently before custom logic. |

### Example Utility
```java
public static void debugPrintDiscovered() {
  var ds = ServiceLocator.getDiscoveryService();
  if (ds != null) System.out.println("Discovered rooms = " + ds.getDiscovered());
}
```

