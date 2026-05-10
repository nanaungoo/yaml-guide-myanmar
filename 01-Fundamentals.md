# 01 — YAML Fundamentals 🟢 Beginner

> YAML ဆိုတာဘာလဲ၊ ဘာကြောင့်သုံးရလဲ၊ Basic syntax များ

---

## YAML ဆိုတာဘာလဲ?

**YAML** (YAML Ain't Markup Language) သည် **human-readable data serialization format** တစ်ခုဖြစ်ပါတယ်။ JSON, XML တို့ထက် **ဖတ်ရလွယ်ကူပြီး** configuration files ရေးတဲ့နေရာမှာ အထူးသုံးပါတယ်။

### YAML ကို ဘာကြောင့်သုံးသလဲ?

| Feature | YAML | JSON | XML |
|---------|------|------|-----|
| Comments | ✅ | ❌ | ✅ |
| Human readable | ⭐⭐⭐ | ⭐⭐ | ⭐ |
| Data types support | Rich | Basic | Limited |
| Multi-document | ✅ | ❌ | ❌ |
| Anchors/Aliases | ✅ | ❌ | ❌ |

### YAML Version များ

- **YAML 1.0** — မူလ version
- **YAML 1.1** — ယနေ့ထိ library အများစု support ပေးတဲ့ version
- **YAML 1.2** — JSON compatibility ပိုကောင်းပြီး specification ရှင်းလင်းထားတဲ့ version

---

## Basic Syntax

### 1. Comments

```yaml
# ဒါက comment ဖြစ်ပါတယ်
# YAML မှာ single-line comments သာ ရပါတယ်
name: "John"  # inline comment
```

> **မှတ်ချက်:** YAML မှာ multi-line comments (`/* */`) မရှိပါ။

### 2. Key-Value Pairs (အခြေခံ structure)

```yaml
name: "Aung Aung"
age: 25
city: "Yangon"
```

- Key နဲ့ Value ကို **colon (`:`) + space** နဲ့ ခွဲပါတယ်
- Indentation အတွက် **spaces** သာသုံးပါ (tabs မသုံးပါနဲ့)

### 3. Indentation — အရေးကြီးဆုံး rules

```yaml
# ✅ Correct — 2 spaces
server:
  host: "localhost"
  port: 8080

# ❌ Wrong — tabs သုံးထားတယ် (error ဖြစ်မယ်)
# server:
# 	host: "localhost"
```

**Rules:**
- **Spaces** သာသုံးပါ, tabs မသုံးပါနဲ့
- **Consistent indentation** — level တစ်ခုထဲမှာ space count တူရမယ်
- Standard practice: **2 spaces** per level

### 4. Scalars — Basic Data Values

```yaml
# String (string သုံးမျိုးရှိတယ်)
unquoted: Hello World          # unquoted string
single: 'Hello "World"'        # single-quoted
double: "Hello\nWorld"         # double-quoted (escape sequences support)

# Numbers
integer: 42
float: 3.14
scientific: 1.2e+3
octal: 0o14        # 0o prefix = octal
hex: 0x0C          # 0x prefix = hexadecimal

# Boolean
yes_value: true
no_value: false
# YAML 1.1: yes/no, on/off, true/false ကို boolean အဖြစ် ဖတ်တယ်

# Null
empty: null
also_empty: ~
```

### 5. String Types (အသေးစိတ်)

```yaml
# Unquoted string
greeting: Hello World

# Single-quoted — escape characters မလုပ်ဘူး
path: 'C:\Users\test'     # backslash ကို literal အတိုင်းထားတယ်

# Double-quoted — escape characters လုပ်တယ်
newline: "Line1\nLine2"   # \n = newline
tab: "Col1\tCol2"        # \t = tab
quote: "She said \"Hi\"" # \" = escaped quote
```

---

## Key Terminology

| Term | Meaning |
|------|---------|
| **Scalar** | Single value (string, number, boolean, null) |
| **Sequence** | Ordered list (array) |
| **Mapping** | Key-value pairs (dictionary/object) |
| **Document** | One complete YAML structure |
| **Directive** | Instructions to parser (`%YAML`, `%TAG`) |
| **Node** | Any value in YAML tree |

---

## Practice Exercise

အောက်ပါ data ကို YAML format နဲ့ ရေးကြည့်ပါ:

```
Student:
  Name: "Mg Mg"
  Age: 20
  Subjects:
    - Mathematics
    - Physics
    - Chemistry
  Passed: true
```

<details>
<summary>Answer</summary>

```yaml
student:
  name: "Mg Mg"
  age: 20
  subjects:
    - Mathematics
    - Physics
    - Chemistry
  passed: true
```

</details>

---

**နောက် section:** [02 — Data Types](./02-Data-Types.md)
