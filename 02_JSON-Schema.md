# OCI Policy Statement JSON Schema (v1.0)

This document describes the normalized JSON output for OCI IAM policy statements after parsing, optional DEFINE substitutions, and optional identity-domain normalization.

---

## Top-Level Object

Top-level payload:

| Field | Type | Description |
|---|---|---|
| `schema_version` | `string` | Current schema version (`"1.0"`) |
| `statements` | `list[object]` | Parsed statement objects |
| `diagnostics` | `object` (optional) | Present when `error_mode="report"` |

Statement types and required keys (inside `statements`):

| Key | allow / deny | admit / deny_admit | endorse / deny_endorse | define |
|---|---|---|---|---|
| `kind` | required | required | required | required |
| `subject` | required | required | required | - |
| `actions` | required | required | required | - |
| `resources` | required | required | required | - |
| `location` | required | required | - | - |
| `source` | - | required | - | - |
| `target` | - | - | required | - |
| `symbol` | - | - | - | required |
| `def` | - | - | - | required |
| `conditions` | optional | optional | optional | - |
| `span` | optional | optional | optional | optional |
| `source_text` | optional | optional | optional | optional |

Notes:
- `subject.values` can contain multiple entries (for example, `group A, B`).
- `span` and `source_text` are included only when `include_spans=True`.
- `source` (object) is reserved for ADMIT source tenancy; `source_text` is separate span metadata.

---

## Core Objects

### `subject`

| Field | Type | Description |
|---|---|---|
| `type` | `string` | Principal category |
| `values` | `list[object]` | Each item has `label` and optional `identity_domain` |

`subject.type` values:

| Value | Meaning |
|---|---|
| `service` | OCI service principal |
| `group` | Group by name |
| `group-id` | Group by OCID |
| `dynamic-group` | Dynamic group by name |
| `dynamic-group-id` | Dynamic group by OCID |
| `any-user` | Wildcard for any user |
| `any-group` | Wildcard for any group |
| `unknown` | Fallback when unrecognized |

`subject.values` entry shape:

| Field | Type | Description |
|---|---|---|
| `label` | `string` | Name or OCID |
| `identity_domain` | `string` (optional) | Identity domain for `Domain/Name` or `default_identity_domain` |

**Examples:**

Service subject:
```
Allow service faas to read keys in tenancy
```
```json
"subject": {"type": "service", "values": [{"label": "faas"}]}
```

Group list:
```
Allow group Admins, Developers to manage all-resources in tenancy
```
```json
"subject": {
  "type": "group",
  "values": [{"label": "Admins"}, {"label": "Developers"}]
}
```

Group with identity domain:
```
Allow group CorpDom/Admins to read keys in tenancy
```
```json
"subject": {
  "type": "group",
  "values": [{"label": "Admins", "identity_domain": "CorpDom"}]
}
```

Quoted identity domain alongside a regex condition in the same statement (these could previously interfere with each other at the lexer level - a `PATTERN` starting later in the statement could be mis-triggered by the `/` separating a quoted `'domain'/'group'` subject, consuming everything up to the real regex condition; fixed by excluding unescaped single quotes from `PATTERN`):
```
Allow group 'identity-domain'/'group' to manage all-resources in tenancy where target.user.name = /somepattern/
```
```json
"subject": {
  "type": "group",
  "values": [{"label": "group", "identity_domain": "identity-domain"}]
},
"conditions": {
  "type": "group",
  "mode": "all",
  "items": [
    {"type": "clause", "node": {"lhs": "target.user.name", "op": "eq", "rhs": {"type": "regex", "value": "/somepattern/", "pattern": "somepattern"}}}
  ]
}
```

---

### `actions`

| Field | Type | Description |
|---|---|---|
| `type` | `string` | `verbs` or `permissions` |
| `values` | `list[string]` | Verb or permission values |

`actions.type` values:

| Value | Meaning |
|---|---|
| `verbs` | OCI verbs (`manage`, `use`, `read`, `inspect`, and `associate` in ENDORSE) |
| `permissions` | Permission names (from `{...}` or custom verb tokens) |
| `unknown` | Appears only when parsing errors prevent a valid action from being resolved |

**Examples:**

Verb:
```
Allow group Admins to read keys in tenancy
```
```json
"actions": {"type": "verbs", "values": ["read"]}
```

Permissions:
```
Allow service faas to {KEY_READ, KEY_WRITE} in tenancy
```
```json
"actions": {"type": "permissions", "values": ["key_read", "key_write"]}
```

**ENDORSE permission-list shorthand** - live-validated against OCI: when ENDORSE uses a specific permission list, `TO` and the resource-type are both dropped entirely (permissions already imply their own resource, so restating it is redundant). This is a distinct grammar rule, not just an optional resource - `ENDORSE ... TO {PERM, ...} <resource> IN ...` (with `TO` and a resource) is still separately valid and unaffected:
```
Endorse group test_conditions_group {BUCKET_INSPECT} in any-tenancy
```
```json
{
  "kind": "endorse",
  "subject": {"type": "group", "values": [{"label": "test_conditions_group"}]},
  "target": {"type": "any-tenancy", "values": []},
  "actions": {"type": "permissions", "values": ["bucket_inspect"]},
  "resources": {"type": "unknown", "values": []}
}
```

---

### `resources`

| Field | Type | Description |
|---|---|---|
| `type` | `string` | `all-resources` or `specific` |
| `values` | `list[string]` | Empty for `all-resources`, otherwise resource family names |

**Examples:**

All resources:
```
Allow group Admins to manage all-resources in tenancy
```
```json
"resources": {"type": "all-resources", "values": []}
```

Specific resource family:
```
Allow group Admins to read buckets in tenancy
```
```json
"resources": {"type": "specific", "values": ["buckets"]}
```

Notes:
- `resources.type` may be `unknown` when syntax errors prevent a resource from being resolved.
- For ENDORSE specifically, `unknown` can also be a **legitimate, error-free** result: `ENDORSE ... {PERM1, PERM2, ...} IN ...` (see the ENDORSE permission-list note under `actions` below) has no `TO`/resource-type at all, live-validated against OCI, so `resources` falls back to `{"type": "unknown", "values": []}` with `diagnostics.error_count == 0`. Check `diagnostics` rather than assuming `unknown` always means a parse error.

---

### `location`

| Field | Type | Description |
|---|---|---|
| `type` | `string` | `tenancy`, `compartment_name`, `compartment-id`, `compartment-path`, or `unknown` |
| `values` | `list[string]` | Location values (path order preserved) |

**Examples:**

Tenancy:
```
Allow group Admins to read buckets in tenancy
```
```json
"location": {"type": "tenancy", "values": []}
```

Compartment name:
```
Allow group Admins to read buckets in compartment Apps
```
```json
"location": {"type": "compartment_name", "values": ["Apps"]}
```

Compartment path:
```
Allow group Admins to read buckets in compartment root:apps:prod
```
```json
"location": {"type": "compartment-path", "values": ["root", "apps", "prod"]}
```

Compartment OCID:
```
Allow group Admins to read buckets in compartment ocid1.compartment.oc1..aaaa
```
```json
"location": {"type": "compartment-id", "values": ["ocid1.compartment.oc1..aaaa"]}
```

Notes:
- `location.type` may be `unknown` when syntax errors prevent a location from being resolved.

---

### `source` (ADMIT)

| Field | Type | Description |
|---|---|---|
| `type` | `string` | `tenancy`, `tenancy_id`, or `any-tenancy` |
| `values` | `list[string]` | Tenancy alias or OCID values. Empty for `any-tenancy`. |

**Examples (no DEFINE substitution):**

Tenancy alias:
```
Admit group Admins of tenancy SrcTenancy to read buckets in tenancy
```
```json
"source": {"type": "tenancy", "values": ["SrcTenancy"]}
```

Any tenancy:
```
Admit any-user of any-tenancy to manage object-family in tenancy
Admit any-group of any-tenancy to manage object-family in tenancy
```
```json
"source": {"type": "any-tenancy", "values": []}
```

**`OF ANY-TENANCY` is only valid with the `any-user` or `any-group` wildcard subjects** - this is grammar-enforced, not just a runtime convention: `Admit group X of any-tenancy ...` (or `dynamic-group`/`service`) is a syntax error, matching what OCI itself accepts. `OF TENANCY <name>` has no such restriction and works with any subject type.

Note: `tenancy_id` appears only when `define_subs=True` resolves the alias to an OCID; `any-tenancy` is unaffected by `define_subs` since there's no alias to resolve.

Notes:
- `source.type` may be `unknown` when syntax errors prevent a source from being resolved.

**Examples (with DEFINE substitution):**

Tenancy OCID:
```
Define tenancy SrcTenancy as ocid1.tenancy.oc1..src
Admit group Admins of tenancy SrcTenancy to read buckets in tenancy
```
```json
"source": {"type": "tenancy_id", "values": ["ocid1.tenancy.oc1..src"]}
```

---

### `target` (ENDORSE)

| Field | Type | Description |
|---|---|---|
| `type` | `string` | `any-tenancy`, `tenancy`, `tenancy_id`, `compartment_name`, `compartment-path`, or `unknown` |
| `values` | `list[string]` | Empty for `any-tenancy`; tenancy alias/OCID for `tenancy`/`tenancy_id`; compartment path segments for `compartment_name`/`compartment-path` |
| `tenancy` | `string` (optional) | Owning tenancy alias. **Only present** for `compartment_name`/`compartment-path` targets - this is the only `target` shape with more than `type`/`values`. |

**Examples (no DEFINE substitution):**

Any tenancy:
```
Endorse group Admins to manage all-resources in any-tenancy
```
```json
"target": {"type": "any-tenancy", "values": []}
```

Named tenancy:
```
Endorse group Admins to manage all-resources in tenancy ConsumerTenancy
```
```json
"target": {"type": "tenancy", "values": ["ConsumerTenancy"]}
```

Compartment of a tenancy (`IN COMPARTMENT <path> OF TENANCY <name>`):
```
Endorse group test_conditions_group to manage object-family in compartment foo of tenancy bar
```
```json
"target": {"type": "compartment_name", "values": ["foo"], "tenancy": "bar"}
```

Nested compartment path of a tenancy:
```
Endorse group test_conditions_group to manage object-family in compartment Root:Apps of tenancy bar
```
```json
"target": {"type": "compartment-path", "values": ["Root", "Apps"], "tenancy": "bar"}
```

Notes:
- `target.type` may be `unknown` when syntax errors prevent a target from being resolved.
- `define_subs` currently does **not** resolve `compartment_name`/`compartment-path` targets (the compartment name/path and `tenancy` alias are left as-is even with `define_subs=True`) - only plain `tenancy`/`tenancy_id` targets are substituted today.

Note: `tenancy_id` appears only when `define_subs=True` resolves the alias to an OCID.

**Examples (with DEFINE substitution):**

Tenancy OCID:
```
Define tenancy ConsumerTenancy as ocid1.tenancy.oc1..consumer
Endorse group Admins to manage all-resources in tenancy ConsumerTenancy
```
```json
"target": {"type": "tenancy_id", "values": ["ocid1.tenancy.oc1..consumer"]}
```

---

### `conditions`

Conditions appear only when a `WHERE` clause exists.

| Field | Type | Description |
|---|---|---|
| `type` | `string` | Always `group` |
| `mode` | `string` | `all` or `any` |
| `items` | `list[object]` | Clause or group nodes |

Clause object:

| Field | Type | Description |
|---|---|---|
| `type` | `string` | Always `clause` |
| `node` | `object` | Clause contents (see below) |

Clause node fields:

| Field | Type | Description |
|---|---|---|
| `lhs` | `string` | Attribute path, for example `request.region` |
| `op` | `string` | Normalized operator (see table below) |
| `rhs` | `object` (optional) | Typed right-hand value. **Absent** for `exists` and `not_exists` - a presence check has no value to compare against. |

Operator mapping:

| Operator | Normalized `op` |
|---|---|
| `=` | `eq` |
| `!=` | `neq` |
| `IN (...)` | `in` |
| `NOT IN (...)` | `not_in` |
| `BEFORE` | `before` |
| `AFTER` | `after` |
| `BETWEEN ... AND ...` | `between` |
| `<lhs>` (bare, no operator) | `exists` |
| `NOT <lhs>` | `not_exists` |

`rhs.type` values:

| Type | Shape | Meaning |
|---|---|---|
| `literal` | `{ "type": "literal", "value": "GetKeyVersion" }` | Plain string or bare token |
| `ocid` | `{ "type": "ocid", "value": "ocid1.compartment.oc1..example" }` | OCI OCID value |
| `regex` | `{ "type": "regex", "value": "/__PSM*/", "pattern": "__PSM*" }` | Regex pattern |
| `list` | `{ "type": "list", "values": [ { "type": "literal", "value": "us-ashburn-1" }, ... ] }` | List of typed values |
| `range` | `{ "type": "range", "from": { "type": "literal", "value": "2024-01-01T00:00:00Z" }, "to": { "type": "literal", "value": "2024-12-31T23:59:59Z" } }` | Range for BETWEEN |

**Examples:**

**Flat conditions (literal, list, and range)**:
```
Allow group Admins to manage all-resources in tenancy where request.operation = 'GetKeyVersion'
and request.region in ('us-ashburn-1','us-phoenix-1')
and request.time between '2024-01-01T00:00:00Z' and '2024-12-31T23:59:59Z'
```
```json
"conditions": {
  "type": "group",
  "mode": "all",
  "items": [
    {"type": "clause", "node": {"lhs": "request.operation", "op": "eq", "rhs": {"type": "literal", "value": "GetKeyVersion"}}},
    {"type": "clause", "node": {"lhs": "request.region", "op": "in", "rhs": {"type": "list", "values": [
      {"type": "literal", "value": "us-ashburn-1"},
      {"type": "literal", "value": "us-phoenix-1"}
    ]}}},
    {"type": "clause", "node": {"lhs": "request.time", "op": "between", "rhs": {"type": "range",
      "from": {"type": "literal", "value": "2024-01-01T00:00:00Z"},
      "to": {"type": "literal", "value": "2024-12-31T23:59:59Z"}
    }}}
  ]
}
```

**Regex condition**:
```
Allow group Admins to manage all-resources in tenancy where target.user.name = /__PSM*/
```
```json
"conditions": {
  "type": "group",
  "mode": "all",
  "items": [
    {"type": "clause", "node": {"lhs": "target.user.name", "op": "eq", "rhs": {"type": "regex", "value": "/__PSM*/", "pattern": "__PSM*"}}}
  ]
}
```

**NOT IN condition**:
```
Allow group Admins to manage all-resources in tenancy where request.operation not in ('ListBuckets')
```
```json
"conditions": {
  "type": "group",
  "mode": "all",
  "items": [
    {"type": "clause", "node": {"lhs": "request.operation", "op": "not_in", "rhs": {"type": "list", "values": [
      {"type": "literal", "value": "ListBuckets"}
    ]}}}
  ]
}
```

**Presence checks (`exists` / `not_exists`)** - a bare attribute path with no operator/value checks whether it's present at all (for example, whether a tag key exists on the resource); prefixing it with `NOT` checks the opposite. Note `rhs` is absent for both:
```
Allow group Admins to manage all-resources in tenancy where any {
  not target.resource.tag.Foo.Bar,
  target.resource.tag.Foo.Bar != 'baz'
}
```
```json
"conditions": {
  "type": "group",
  "mode": "any",
  "items": [
    {"type": "clause", "node": {"lhs": "target.resource.tag.Foo.Bar", "op": "not_exists"}},
    {"type": "clause", "node": {"lhs": "target.resource.tag.Foo.Bar", "op": "neq", "rhs": {"type": "literal", "value": "baz"}}}
  ]
}
```

**Nested conditions (mixed ANY/ALL) - Note: Per OCI docs not supported but still supported in this tool**:
```
Allow group Admins to manage all-resources in tenancy where any {
  request.region = 'us-ashburn-1',
  all { request.user.name = /__PSM*/ }
}
```
```json
"conditions": {
  "type": "group",
  "mode": "any",
  "items": [
    {"type": "clause", "node": {"lhs": "request.region", "op": "eq", "rhs": {"type": "literal", "value": "us-ashburn-1"}}},
    {"type": "group", "mode": "all", "items": [
      {"type": "clause", "node": {"lhs": "request.user.name", "op": "eq", "rhs": {"type": "regex", "value": "/__PSM*/", "pattern": "__PSM*"}}}
    ]}
  ]
}
```

---

### `symbol` and `def` (DEFINE)

`symbol`:

| Field | Type | Description |
|---|---|---|
| `type` | `string` | `tenancy`, `group`, `dynamic-group`, `compartment` |
| `name` | `string` | Alias name from the policy |

`def`:

| Field | Type | Description |
|---|---|---|
| `type` | `string` | Always `ocid` |
| `value` | `string` | OCID string |

Example:
```json
{
  "kind": "define",
  "symbol": {"type": "group", "name": "Admins"},
  "def": {"type": "ocid", "value": "ocid1.group.oc1..aaaa"}
}
```

---

## Examples

*Note*: "Deny" statements are optional features that can be enabled in a env and they just result in adding "deny" to the beginning of the statement for admin/endorse or switching "allow" to "deny" for the base use case: ex https://docs.oracle.com/en-us/iaas/Content/Identity/policysyntax/denypolicies.htm

### Allow / Deny

Policy:
```
Allow group Admins, Developers to manage all-resources in tenancy
```

Output:
```json
{
  "kind": "allow",
  "subject": {
    "type": "group",
    "values": [
      {"label": "Admins"},
      {"label": "Developers"}
    ]
  },
  "actions": {"type": "verbs", "values": ["manage"]},
  "resources": {"type": "all-resources", "values": []},
  "location": {"type": "tenancy", "values": []}
}
```

### Admit / Deny_Admit

Policy:
```
Admit group Admins of tenancy SrcTenancy to read buckets in compartment Apps
```

Output:
```json
{
  "kind": "admit",
  "subject": {"type": "group", "values": [{"label": "Admins"}]},
  "source": {"type": "tenancy", "values": ["SrcTenancy"]},
  "actions": {"type": "verbs", "values": ["read"]},
  "resources": {"type": "specific", "values": ["buckets"]},
  "location": {"type": "compartment_name", "values": ["Apps"]}
}
```

### Endorse / Deny_Endorse

Policy:
```
Endorse group Admins to manage all-resources in any-tenancy
```

Output:
```json
{
  "kind": "endorse",
  "subject": {"type": "group", "values": [{"label": "Admins"}]},
  "actions": {"type": "verbs", "values": ["manage"]},
  "resources": {"type": "all-resources", "values": []},
  "target": {"type": "any-tenancy", "values": []}
}
```

### Define

Policy:
```
Define group Admins as ocid1.group.oc1..aaaa
```

Output:
```json
{
  "kind": "define",
  "symbol": {"type": "group", "name": "Admins"},
  "def": {"type": "ocid", "value": "ocid1.group.oc1..aaaa"}
}
```

---

## Additional Policy Features

For behavior details and flags, see `docs/sdk/Policy_SDK.md`:
- `define_subs` (DEFINE substitutions to OCIDs)
- `return_filter` (projection and selection)
- `include_spans` (source span metadata)
- `error_mode` (raise/report/ignore)
- `default_tenancy_alias` and `default_identity_domain`
- nested conditions (same‑mode flattening, controlled by `nested_simplify`)
- list/tuple input handling (joined with `\n`) 

# Dynamic Group JSON Schema (v1.0)

This document describes the normalized JSON output for OCI Dynamic Group matching rules.

---

## Top-Level Object

Top-level payload:

| Field | Type | Description |
|---|---|---|
| `schema_version` | `string` | Current schema version (`"1.0"`) |
| `rules` | `list[object]` | Parsed rule objects |
| `diagnostics` | `object` (optional) | Present when `error_mode="report"` |

Each parsed rule object has:

| Field | Type | Description |
|---|---|---|
| `level` | `int` | Depth of the rule tree (outermost group starts at 1) |
| `expr` | `object` | Expression tree (always present) |

---

## Core Objects

`expr` is always a tree with uniform node shapes. There are two node types:

### `expr` (group)

```json
{"type": "group", "mode": "any", "items": [ ... ]}
```

| Field | Type | Description |
|---|---|---|
| `type` | `string` | Always `group` |
| `mode` | `string` | `all` or `any` |
| `items` | `list[object]` | Child nodes (group or clause) |
| `span` | `object` (optional) | Present when `include_spans=True` |
| `source_text` | `string` (optional) | Original text for this node (`include_spans=True`) |

### `expr` item (clause)

```json
{"type": "clause", "node": {"lhs": "resource.type", "op": "eq", "rhs": {"type": "literal", "value": "instance"}}}
```

| Field | Type | Description |
|---|---|---|
| `type` | `string` | Always `clause` |
| `node` | `object` | The actual clause (see below) |

Clause object fields:

| Field | Type | Description |
|---|---|---|
| `lhs` | `string` | Attribute path. Supported values:<br>- `instance.compartment.id`<br>- `instance.id`<br>- `resource.id`<br>- `resource.compartment.id`<br>- `resource.type`<br>- `tag.<tagnamespace>.<tagkey>.value` |
| `op` | `string` | `eq`, `neq`, or `exists` |
| `rhs` | `object` | Present for `eq` and `neq` |
| `span` | `object` (optional) | Present when `include_spans=True` |
| `source_text` | `string` (optional) | Original text for this clause (`include_spans=True`) |

`rhs.type` values:

| Type | Shape | Meaning |
|---|---|---|
| `literal` | `{ "type": "literal", "value": "instance" }` | Plain string or bare token |
| `ocid` | `{ "type": "ocid", "value": "ocid1.compartment.oc1..example" }` | OCI OCID value |
| `regex` | `{ "type": "regex", "value": "/prod.*/", "pattern": "prod.*" }` | Regex pattern |

---

## Examples

### Flat Rule (ALL)

Rule:
```
ALL { instance.compartment.id = 'ocid1.compartment.oc1..example', resource.type = 'instance' }
```

Output:
```json
{
  "schema_version": "1.0",
  "rules": [
    {
      "level": 1,
      "expr": {
        "type": "group",
        "mode": "all",
        "items": [
          {
            "type": "clause",
            "node": {
              "lhs": "instance.compartment.id",
              "op": "eq",
              "rhs": {"type": "ocid", "value": "ocid1.compartment.oc1..example"}
            }
          },
          {
            "type": "clause",
            "node": {
              "lhs": "resource.type",
              "op": "eq",
              "rhs": {"type": "literal", "value": "instance"}
            }
          }
        ]
      }
    }
  ]
}
```

### RHS Type Examples (literal vs ocid vs regex)

Rule:
```
ALL {
  instance.compartment.id = 'ocid1.compartment.oc1..example',
  resource.type = 'instance',
  tag.team.env.value = /prod.*/
}
```

Output (abridged):
```json
{
  "schema_version": "1.0",
  "rules": [
    {
      "level": 1,
      "expr": {
        "type": "group",
        "mode": "all",
        "items": [
          {
            "type": "clause",
            "node": {
              "lhs": "instance.compartment.id",
              "op": "eq",
              "rhs": {"type": "ocid", "value": "ocid1.compartment.oc1..example"}
            }
          },
          {
            "type": "clause",
            "node": {
              "lhs": "resource.type",
              "op": "eq",
              "rhs": {"type": "literal", "value": "instance"}
            }
          },
          {
            "type": "clause",
            "node": {
              "lhs": "tag.team.env.value",
              "op": "eq",
              "rhs": {"type": "regex", "value": "/prod.*/", "pattern": "prod.*"}
            }
          }
        ]
      }
    }
  ]
}
```

### Exists Operator

Rule:
```
ALL { tag.department.operations.value }
```

Output:
```json
{
  "schema_version": "1.0",
  "rules": [
    {
      "level": 1,
      "expr": {
        "type": "group",
        "mode": "all",
        "items": [
          {
            "type": "clause",
            "node": {
              "lhs": "tag.department.operations.value",
              "op": "exists"
            }
          }
        ]
      }
    }
  ]
}
```

### Nested Mixed Modes (Note the SDK explains how to auto-reduce some structues where possible)

Rule:
```
ANY { tag.team.env.value = 'prod', ALL { tag.finance.costcenter.value != '1234' } }
```

Output:
```json
{
  "schema_version": "1.0",
  "rules": [
    {
      "level": 2,
      "expr": {
        "type": "group",
        "mode": "any",
        "items": [
          {
            "type": "clause",
            "node": {
              "lhs": "tag.team.env.value",
              "op": "eq",
              "rhs": {
                "type": "literal",
                "value": "prod"
              }
            }
          },
          {
            "type": "group",
            "mode": "all",
            "items": [
              {
                "type": "clause",
                "node": {
                  "lhs": "tag.finance.costcenter.value",
                  "op": "neq",
                  "rhs": {
                    "type": "literal",
                    "value": "1234"
                  }
                }
              }
            ]
          }
        ]
      }
    }
  ]
}
```

---

## Additional Dynamic Group Features

For behavior details and flags, see `docs/sdk/Dynamic_Group_SDK.md`:
- `nested_simplify` (same-mode flattening and single-child collapse)
- `include_spans` (adds `span` and `source_text`)
- `error_mode` (raise/report/ignore)
- list/tuple input handling (joined with `\n`)