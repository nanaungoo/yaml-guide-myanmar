# 02 — Data Types 🟢 Beginner

> Scalar, Sequence, Mapping — YAML ရဲ့ data structure သုံးမျိုး

---

## 1. Scalar Types

Scalar ဆိုတာ **single value** ဖြစ်ပါတယ်။ YAML မှာ scalar types အမျိုးမျိုးရှိတယ်။

### String

```yaml
# သုံးမျိုးရှိတယ်
plain: Hello World              # unquoted
single_quoted: 'Hello World'   # single-quoted
double_quoted: "Hello World"   # double-quoted

# Block scalars — multiline strings
literal_block: |
  This is line 1
  This is line 2
  This is line 3

folded_block: >
  This is a long
  paragraph that will
  be folded into one line.

# Chomping indicators (newline handling)
keep: |+
  line 1
  line 2

strip: |-
  line 1
  line 2
```

### Block Scalar ရဲ့ Chomping Indicators

| Indicator | Name | Behavior |
|-----------|------|----------|
| `\|` | Literal | Preserve newlines, default clip |
| `>` | Folded | Replace newlines with spaces |
| `|+` | Keep | Keep all trailing newlines |
| `|-` | Strip | Remove all trailing newlines |

### Number

```yaml
# Integer
decimal: 42
octal: 0o52
hexadecimal: 0x2A
binary: 0b101010

# Float
regular: 3.14
scientific: 6.022e23
infinity: .inf
negative_infinity: -.inf
not_a_number: .nan
```

### Boolean

```yaml
# YAML 1.2 (strict)
true_value: true
false_value: false

# YAML 1.1 (lenient) — အောက်ပါတွေကိုလည်း boolean အဖြစ် ဖတ်တယ်
yes: yes
no: no
on: on
off: off
```

### Null

```yaml
empty: null
also_null: ~
implicit:    # value မပေးထားရင် null
```

---

## 2. Sequence (Array / List)

Sequence ဆိုတာ **ordered list of values** ဖြစ်ပါတယ်။

### Basic Sequence

```yaml
# Dash syntax
fruits:
  - Apple
  - Banana
  - Mango

# Inline flow syntax
fruits_inline: [Apple, Banana, Mango]
```

### Nested Sequence

```yaml
# Sequence of sequences
matrix:
  - [1, 2, 3]
  - [4, 5, 6]
  - [7, 8, 9]

# Sequence of mappings
students:
  - name: "Aung Aung"
    age: 20
  - name: "Hla Hla"
    age: 22
```

### Sequence ရဲ့ Key Points

```yaml
# ✅ Mixed types (different types in one sequence)
mixed:
  - "string"
  - 42
  - true
  - null
  - [nested, list]

# ✅ Empty sequence
empty_list: []

# ✅ Multiline sequence (flow style)
compact: [item1, item2, item3]
```

---

## 3. Mapping (Dictionary / Object)

Mapping ဆိုတာ **key-value pairs** ဖြစ်ပါတယ်။

### Basic Mapping

```yaml
# Block style
person:
  name: "Aung Aung"
  age: 25
  city: "Yangon"

# Flow style
person_inline: {name: "Aung Aung", age: 25}
```

### Nested Mapping

```yaml
server:
  database:
    host: "localhost"
    port: 5432
    credentials:
      username: "admin"
      password: "secret"
  cache:
    enabled: true
    ttl: 3600
```

### Complex Key

```yaml
# သာမန် key ထက် ပိုရှုပ်တဲ့ key များ
? [component, version]
: "2.1.0"

? {name: "db", env: "prod"}
: {host: "10.0.0.1", port: 5432}
```

---

## 4. Data Types Summary Table

| Type | Example | Description |
|------|---------|-------------|
| String | `"hello"` | Text data |
| Integer | `42` | Whole numbers |
| Float | `3.14` | Decimal numbers |
| Boolean | `true` / `false` | True/False |
| Null | `null` / `~` | Empty value |
| Sequence | `[1, 2, 3]` | Ordered list |
| Mapping | `{key: val}` | Key-value pairs |

---

## 5. Type Detection (Implicit Tags)

YAML parser က data type ကို **auto-detect** လုပ်ပါတယ်။

```yaml
string_value: "42"      # quoted → always string
integer_value: 42       # no quotes, digits → integer
float_value: 3.14       # no quotes, decimal → float
bool_value: true        # keyword → boolean
null_value: null        # keyword → null
```

> **⚠️ သတိပြုရန်:** `"42"` နဲ့ `42` ကွဲပါတယ်။ Quote ပါရင် string, မပါရင် integer ဖြစ်ပါတယ်။

---

## Practice Exercise

အောက်ပါ data structure ကို YAML နဲ့ ရေးပါ:

```json
{
  "company": "TechCorp",
  "departments": [
    {
      "name": "Engineering",
      "employees": 50,
      "skills": ["Python", "Go", "Rust"]
    },
    {
      "name": "Marketing",
      "employees": 20,
      "skills": ["SEO", "Content"]
    }
  ],
  "active": true
}
```

<details>
<summary>Answer</summary>

```yaml
company: "TechCorp"
departments:
  - name: "Engineering"
    employees: 50
    skills:
      - Python
      - Go
      - Rust
  - name: "Marketing"
    employees: 20
    skills:
      - SEO
      - Content
active: true
```

</details>

---

**နောက် section:** [03 — Configuration Files](./03-Configuration-Files.md)
