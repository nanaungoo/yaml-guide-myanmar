# 04 — Advanced Syntax 🟡 Intermediate

> Anchors, Aliases, Merge Keys, Tags — YAML ရဲ့ အစွမ်းထက်တဲ့ features များ

---

## 1. Anchors (`&`) and Aliases (`*`)

Anchors and Aliases သည် **DRY (Don't Repeat Yourself)** principle ကို YAML မှာ ကျင့်သုံးနိုင်တဲ့ feature ဖြစ်ပါတယ်။

### Basic Anchor & Alias

```yaml
# Anchor သတ်မှတ်တယ် (&name)
defaults: &default_config
  timeout: 30
  retries: 3
  encoding: utf-8

# Alias နဲ့ reference လုပ်တယ် (*name)
development:
  <<: *default_config      # merge key (အောက်မှာ ရှင်းထားတယ်)
  debug: true
  host: localhost

production:
  <<: *default_config
  debug: false
  host: prod.example.com
```

### Inline Anchors

```yaml
# Sequence ထဲမှာ anchor သုံးတာ
colors:
  - &primary "#FF5733"
  - &secondary "#33FF57"
  - "#3357FF"

theme:
  background: *primary
  accent: *secondary
  text: "#000000"
```

### Nested Anchors

```yaml
defaults: &defaults
  adapter: postgres
  encoding: unicode
  pool: &pool_config
    min: 5
    max: 20

development:
  <<: *defaults
  database: myapp_dev

production:
  <<: *defaults
  database: myapp_prod
  pool:
    <<: *pool_config
    max: 50
```

---

## 2. Merge Key (`<<`)

Merge key သည် **mapping တစ်ခုထဲကို နောက်ထပ် mapping ထဲက values တွေ ပေါင်းထည့်**ပေးပါတယ်။

### Merge Behavior

```yaml
base: &base
  name: "default"
  version: 1

extended:
  <<: *base         # base ရဲ့ keys တွေကို ယူထည့်တယ်
  version: 2        # override လုပ်တယ်
  extra: true       # key အသစ် ထပ်ထည့်တယ်

# Result: {name: "default", version: 2, extra: true}
```

### Multiple Merge Sources

```yaml
base: &base
  timeout: 30
  retries: 3

security: &security
  ssl: true
  verify: true

server:
  <<: [*base, *security]    # နှစ်ခုလုံး merge လုပ်တယ်
  host: example.com

# Result: {timeout: 30, retries: 3, ssl: true, verify: true, host: "example.com"}
```

> **⚠️ သတိပြုရန်:** Merge key မှာ နောက်ပေါ်လာတဲ့ key က အရင်ပေါ်တာကို **override** လုပ်ပါတယ်။

---

## 3. Tags — Explicit Type Casting

Tags သည် YAML parser ကို **data type ကို explicitly သတ်မှတ်**ပေးတာ ဖြစ်ပါတယ်။

### Built-in Tags

```yaml
# String
explicit_string: !!str 42          # "42" (string ဖြစ်မယ်)

# Integer
explicit_int: !!int "42"           # 42 (integer ဖြစ်မယ်)

# Float
explicit_float: !!float "3.14"     # 3.14 (float ဖြစ်မယ်)

# Boolean
explicit_bool: !!bool "true"       # true (boolean ဖြစ်မယ်)

# Null
explicit_null: !!null ""           # null

# Binary (base64)
binary_data: !!binary |
  R0lGODlhAQABAIAAAP///wAAACH5BAEAAAAALAAAAAABAAEAAAICRAEAOw==

# Timestamp
release_date: !!timestamp 2024-01-15T10:30:00Z
```

### YAML 1.1 vs 1.2 Tag Differences

```yaml
# YAML 1.1 — ဒီ values တွေကို boolean/float အဖြစ် ဖတ်တယ်
boolean_like: yes        # true (boolean)
float_like: .inf         # infinity (float)

# YAML 1.2 — ဒီ values တွေကို string အဖြစ် ဖတ်တယ်
string_like: yes         # "yes" (string)
string_inf: .inf         # ".inf" (string)
```

### Custom Tags (Application-specific)

```yaml
# Application-specific tags
person: !Person
  name: "Aung Aung"
  age: 25

coordinate: !Point
  x: 10.5
  y: 20.3

database: !Database
  host: localhost
  port: 5432
```

---

## 4. Complex Keys (Multi-line Keys)

```yaml
# Key ကို flow sequence နဲ့ သတ်မှတ်တာ
? [hostname, port]
: server configuration

# Key ကို flow mapping နဲ့ သတ်မှတ်တာ
? {name: db, env: prod}
: {host: 10.0.0.1, port: 5432}

# Nested complex keys
?
  name: api
  version: 2
:
  endpoints:
    - /users
    - /posts
```

---

## 5. Advanced Flow Collections

```yaml
# Nested flow mappings
api: {endpoints: {users: "/api/users", posts: "/api/posts"}, version: 2}

# Nested flow sequences
matrix: [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

# Mixed flow/block
config:
  servers: [{host: a.com, port: 80}, {host: b.com, port: 443}]
  databases:
    - {name: primary, host: db1.example.com}
    - {name: replica, host: db2.example.com}
```

---

## 6. Alias ရဲ့ Limitations

```yaml
# ❌ Forward reference မရပါ (ရှေ့မှာ မသတ်မှတ်ရသေးတာကို reference လုပ်မရ)
server:
  host: *not_defined_yet    # ERROR!

# ✅ ရှေ့မှာ define လုပ်ပြီးမှ reference လုပ်ရတယ်
defaults: &defaults
  timeout: 30

server:
  <<: *defaults
```

---

## Practice Exercise

အောက်ပါ config pattern ကို anchors/aliases/merge keys သုံးပြီး refactor လုပ်ပါ:

```yaml
development:
  database:
    host: localhost
    port: 5432
    pool: 5
  logging:
    level: debug
    output: stdout

staging:
  database:
    host: staging-db.example.com
    port: 5432
    pool: 10
  logging:
    level: info
    output: stdout

production:
  database:
    host: prod-db.example.com
    port: 5432
    pool: 20
  logging:
    level: warn
    output: file
```

<details>
<summary>Answer</summary>

```yaml
_db_defaults: &db_defaults
  port: 5432

_logging_defaults: &logging_defaults
  output: stdout

development:
  database:
    <<: *db_defaults
    host: localhost
    pool: 5
  logging:
    <<: *logging_defaults
    level: debug

staging:
  database:
    <<: *db_defaults
    host: staging-db.example.com
    pool: 10
  logging:
    <<: *logging_defaults
    level: info

production:
  database:
    <<: *db_defaults
    host: prod-db.example.com
    pool: 20
  logging:
    level: warn
    output: file
```

</details>

---

**နောက် section:** [05 — Multi-Document](./05-Multi-Document.md)
