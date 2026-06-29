# 🐉 rde_property

**RDE Next-Gen Property Hub — Phase 1 of 5**

[![RDE Ecosystem](https://img.shields.io/badge/RDE-Ecosystem-8b5cf6?style=flat-square)](https://rd-elite.com)
[![ox_core](https://img.shields.io/badge/ox__core-exclusive-ef4444?style=flat-square)](https://github.com/overextended/ox_core)
[![Version](https://img.shields.io/badge/version-1.0.0--alpha-22c55e?style=flat-square)](https://github.com/RedDragonElite/rde_property)
[![License](https://img.shields.io/badge/license-Black%20Flag%20v6.66-1a1a1a?style=flat-square)](LICENSE)
[![Free Forever](https://img.shields.io/badge/Tebex-Never-ef4444?style=flat-square)](https://rd-elite.com)

Universal property access gateway. One resource that makes all RDE housing scripts talk to each other.

---

## The Problem It Solves

`rde_doors`, `rde_ipl`, `rde_elevators`, and `rde_organizations` all had their own isolated access systems. A door had an `owner_charid`. An IPL had an `owner_identifier`. There was no way to say "this door, this interior, and this elevator all belong to the same property."

`rde_property` fixes this with one table and one export:

```lua
-- Any resource, anywhere:
local allowed, reason = exports.rde_property:canAccess(propertyId, source)
```

---

## Architecture — Next Gen Housing

```
                    rde_property (this)
                    ┌──────────────────────────────────┐
                    │  PropertyID registry             │
                    │  rde_property_links table        │
                    │  StateBag per property           │
                    │  exports.canAccess()             │
                    │  Zero DB-calls at runtime        │
                    └──────────┬───────────────────────┘
                               │ exports
            ┌──────────────────┼──────────────────────┐
            │                  │                       │
       rde_doors          rde_ipl              rde_organizations
       Phase 2            Phase 3              Phase 5
       (canAccess         (instance ↔          (org-owned
       integration)       property bridge)     properties)
```

### Phase Rollout

| Phase | Resource | Status |
|-------|----------|--------|
| 1 | `rde_property` | ✅ This resource |
| 2 | `rde_doors` | 🔜 canAccess() integration |
| 3 | `rde_ipl` | 🔜 Instance ↔ property bridge |
| 4 | `rde_elevators` | 🔜 Floor access control |
| 5 | `rde_organizations` | 🔜 Org-owned properties |

---

## Database Schema

Two tables. No join table explosion.

```sql
-- The property registry
rde_properties (
    id            VARCHAR(50)   PRIMARY KEY,    -- 'prop_{hex}'
    name          VARCHAR(100)  NOT NULL,
    category      VARCHAR(50)   DEFAULT 'other',
    owner_charid  VARCHAR(50)   NULL,           -- ox_core charId
    access_list   LONGTEXT      DEFAULT '[]',   -- JSON charId array
    group_access  LONGTEXT      DEFAULT NULL,   -- JSON {groupName: minGrade}
    locked        TINYINT(1)    DEFAULT 1,
    metadata      LONGTEXT      DEFAULT NULL,   -- JSON key/value store
    created_at    TIMESTAMP,
    updated_at    TIMESTAMP ON UPDATE
)

-- The universal link table (replaces N join tables)
rde_property_links (
    id            INT AUTO_INCREMENT PRIMARY KEY,
    property_id   VARCHAR(50)   NOT NULL,       -- FK → rde_properties.id
    resource_name VARCHAR(50)   NOT NULL,       -- 'rde_doors', 'rde_ipl', ...
    resource_id   VARCHAR(100)  NOT NULL,       -- door ID / IPL instance_id / ...
    link_type     VARCHAR(50)   DEFAULT 'primary', -- 'entry', 'garage', 'interior', ...
    UNIQUE KEY uq_resource (resource_name, resource_id)
)
```

---

## Export API

### Access Control

```lua
-- The primary export. Used by rde_doors, rde_ipl, etc.
-- Returns: allowed (bool), reason (string)
local ok, reason = exports.rde_property:canAccess(propertyId, source)
-- reason: 'owner' | 'access_list' | 'group:police:2' | 'admin' | 'no_access' | 'not_found'

-- Check if charId is owner
local isOwner = exports.rde_property:isOwner(propertyId, charId)

-- Check if caller is admin (uses triple-layer: ACE → ox_core groups → false)
local admin = exports.rde_property:isAdmin(source)
```

### Reading Properties

```lua
-- Single property (safe, no access lists exposed)
local prop = exports.rde_property:getProperty(propertyId)
-- { id, name, category, owner_charid, locked, metadata, link_count }

-- All properties
local all = exports.rde_property:getAllProperties()

-- Properties owned by a charId
local owned = exports.rde_property:getPropertiesByOwner(charId)
```

### Creating / Deleting

```lua
-- Create (returns propId or nil, error)
local propId, err = exports.rde_property:createProperty(
    'Eclipse Tower Suite 4',   -- name
    'apartment',               -- category
    {                          -- opts (optional)
        owner_charid = '42',
        locked       = true,
        metadata     = { ipl_id = 'eclipse_suite_4', floors = 3 },
    }
)

-- Delete
local ok = exports.rde_property:deleteProperty(propId)
```

### Ownership & Access

```lua
exports.rde_property:setOwner(propId, charId)     -- charId = nil to clear
exports.rde_property:setLocked(propId, locked)    -- locked = nil to toggle
exports.rde_property:addAccess(propId, charId)
exports.rde_property:removeAccess(propId, charId)
exports.rde_property:addGroupAccess(propId, 'police', 2)   -- grade >= 2
exports.rde_property:removeGroupAccess(propId, 'police')
```

### Links

```lua
-- Link rde_doors door to this property
exports.rde_property:linkResource(propId, 'rde_doors', 'door_abc123', 'entry')

-- Link rde_ipl instance
exports.rde_property:linkResource(propId, 'rde_ipl', 'ipl_eclipse_1234', 'interior')

-- Get all links for a property (optionally filtered by resource)
local links = exports.rde_property:getLinks(propId, 'rde_doors')
-- {{ resource_name='rde_doors', resource_id='door_abc123', link_type='entry' }, ...}

-- Reverse lookup: find property from a door ID
local propId = exports.rde_property:getPropertyByLink('rde_doors', 'door_abc123')

-- Unlink
exports.rde_property:unlinkResource('rde_doors', 'door_abc123')
```

### Metadata (arbitrary key/value on any property)

```lua
exports.rde_property:setMetadata(propId, 'floor_count', 3)
exports.rde_property:setMetadata(propId, 'rent_price', 5000)
local floors = exports.rde_property:getMetadata(propId, 'floor_count')
```

---

## Server Events Emitted

Other resources can listen to these:

```lua
AddEventHandler('rde_property:created',      function(propId, prop) end)
AddEventHandler('rde_property:deleted',      function(propId) end)
AddEventHandler('rde_property:ownerChanged', function(propId, newCharId) end)
AddEventHandler('rde_property:lockChanged',  function(propId, locked) end)
AddEventHandler('rde_property:accessChanged',function(propId, accessList) end)
AddEventHandler('rde_property:linked',       function(propId, resourceName, resourceId, linkType) end)
AddEventHandler('rde_property:unlinked',     function(propId, resourceName, resourceId) end)
```

---

## Admin Commands

| Command | Description |
|---------|-------------|
| `/property` | Open admin context menu |
| `/proplist` | List all properties (server console) |
| `/propinfo [id]` | Show full property info |
| `/propcreate [category] [name]` | Create a property |
| `/propdel [id]` | Delete a property |
| `/propowner [id] [charId\|clear]` | Set/clear owner |
| `/proplock [id]` | Toggle lock state |
| `/proplink [propId] [resource] [resourceId] [type]` | Link a resource |
| `/propunlink [resource] [resourceId]` | Unlink a resource |

ACE permission: `rde.property.admin` (also respects ox_core groups from config)

---

## Install

```
ensure oxmysql
ensure ox_lib
ensure ox_core
ensure rde_property
```

DB tables are auto-created on first start. No manual SQL needed.

---

## Phase 2 Integration Preview (rde_doors)

When Phase 2 is ready, rde_doors will replace its internal `HasAccess()` check with:

```lua
-- In rde_doors server.lua (Phase 2):
local propId = exports.rde_property:getPropertyByLink('rde_doors', doorId)
if propId then
    local allowed, reason = exports.rde_property:canAccess(propId, source)
    if allowed then -- open door
    end
end
```

One access check, all resources, one source of truth.

---

## RDE Ecosystem

| Resource | Description |
|----------|-------------|
| [rde_doors](https://github.com/RedDragonElite/rde_doors) | Advanced door management (Phase 2 integration) |
| [rde_ipl](https://github.com/RedDragonElite/rde_ipl) | IPL interior system (Phase 3 integration) |
| [rde_organizations](https://github.com/RedDragonElite/rde_organizations) | Multi-org HR system (Phase 5 integration) |
| [rde_nostr_log](https://github.com/RedDragonElite/rde_nostr_log) | Decentralized event logging |

**[rd-elite.com](https://rd-elite.com) · [github.com/RedDragonElite](https://github.com/RedDragonElite) · [coxdocs.dev](https://coxdocs.dev)**
