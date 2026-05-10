# 10 — Best Practices 🔴 Advanced

> Production tips, Security, Performance, Style Guide

---

## 1. Formatting & Style

### Indentation

```yaml
# ✅ 2 spaces (recommended)
server:
  host: localhost
  port: 8080

# ❌ 4 spaces (wasteful for deep nesting)
server:
    host: localhost
    port: 8080

# ❌ NEVER use tabs
# server:
# 	host: localhost   # ERROR!
```

### Key Naming

```yaml
# ✅ snake_case (most common)
database_host: localhost
max_connections: 100

# ✅ kebab-case (Kubernetes style)
database-host: localhost
max-connections: 100

# ❌ Mixed styles in same file
databaseHost: localhost   # camelCase
max_connections: 100       # snake_case — inconsistent!
```

### Quoting Rules

```yaml
# ✅ No quotes needed for simple strings
name: hello
version: 1.0

# ✅ Quotes for special characters
path: "/usr/local/bin"
message: "Hello: World"
key: "yes"          # ဒါမှ YAML 1.1 မှာ boolean မဖြစ်မယ်

# ✅ Quotes for leading/trailing spaces
padded: "  hello  "

# ✅ Multiline — use block scalars
description: |
  This is a long
  multiline description
  that preserves newlines.
```

---

## 2. Security Best Practices

### Secrets Management

```yaml
# ❌ NEVER hardcode secrets
database:
  password: "supersecret"    # DON'T DO THIS

# ✅ Use environment variables
database:
  password: ${DB_PASSWORD}

# ✅ Use external secret references (Kubernetes)
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: password

# ✅ Use sealed secrets or external-secrets operator
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-secret
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: db-secret
  data:
    - secretKey: password
      remoteRef:
        key: secret/data/db
        property: password
```

### Input Validation

```python
# Python — အမြဲ safe_load သုံးပါ
import yaml

# ❌ NEVER use yaml.load() without Loader
data = yaml.load(file)  # SECURITY RISK!

# ✅ Always use safe_load
data = yaml.safe_load(file)

# ✅ Or explicitly specify Loader
data = yaml.load(file, Loader=yaml.SafeLoader)
```

### YAML Deserialization Attacks

```yaml
# ⚠️ ဒါကို safe_load နဲ့ ဖတ်ရင် error ဖြစ်မယ်
# ဒါက YAML deserialization attack ဖြစ်ပါတယ်
!!python/object/apply:os.system
  - "rm -rf /"
```

**Rule:** အမြဲ `safe_load` သုံးပါ, `yaml.load()` ကို Loader မပါဘဲ မသုံးပါနဲ့။

---

## 3. Performance Tips

### File Size

```yaml
# ❌ အရမ်းကြီးတဲ့ YAML file တွေ မရေးပါနဲ့
# 10,000+ lines ရှိတဲ့ single file တွေ ရှောင်ပါ

# ✅ Split into multiple files
config/
  database.yaml
  server.yaml
  logging.yaml
```

### Parsing Performance

```python
# ✅ PyYAML — C extension သုံးပါ (libyaml)
# pip install pyyaml  # C extension ပါဝင်ပြီးသား

# ✅ Large files — streaming parse
import yaml

def parse_large_yaml(file_path):
    with open(file_path) as f:
        docs = yaml.safe_load_all(f)
        for doc in docs:
            process(doc)  # တစ်ခုချင်းစီ process လုပ်တယ်
```

### Anchors vs Repeated Data

```yaml
# ❌ Repeated data (file size ပိုကြီးမယ်)
dev:
  timeout: 30
  retries: 3
staging:
  timeout: 30
  retries: 3
prod:
  timeout: 30
  retries: 3

# ✅ Anchors (file size ပိုသေးမယ်, maintain လုပ်ရလွယ်မယ်)
defaults: &defaults
  timeout: 30
  retries: 3

dev:
  <<: *defaults
staging:
  <<: *defaults
prod:
  <<: *defaults
```

---

## 4. Error Handling

### Common YAML Errors

```yaml
# ❌ Indentation error
server:
host: localhost    # wrong indent

# ❌ Tab character
server:
	host: localhost   # tab instead of space

# ❌ Missing space after colon
server:
  host:localhost    # missing space

# ❌ Duplicate keys (last value wins, but confusing)
server:
  host: localhost
  host: 0.0.0.0     # override — ရှောင်သင့်တယ်
```

### Debugging YAML

```bash
# yamllint နဲ့ check
yamllint -d relaxed config.yaml

# Python နဲ့ debug
python -c "
import yaml
try:
    with open('config.yaml') as f:
        data = yaml.safe_load(f)
    print('Valid YAML')
    print(data)
except yaml.YAMLError as e:
    print(f'Error: {e}')
"
```

---

## 5. Documentation

### Inline Comments

```yaml
# ✅ အရေးကြီးတဲ့ values တွေကို comment ထားပါ
server:
  port: 8080          # Default port, change for production
  timeout: 30         # seconds, increase for slow clients
  max_connections: 100 # per worker process
```

### Document Structure

```yaml
# ✅ Section comments
# ============================================
# Database Configuration
# ============================================
database:
  primary:
    host: db-primary.example.com
    port: 5432

# ============================================
# Cache Configuration
# ============================================
cache:
  redis:
    host: cache.example.com
```

---

## 6. Version Control Tips

### .gitignore

```gitignore
# Secrets
*.secret.yaml
secrets/
.env

# Generated
*.generated.yaml
chart/charts/
```

### Diff-friendly YAML

```yaml
# ✅ တစ် key တစ်ကြောင်းစီ — git diff ဖတ်ရလွယ်တယ်
features:
  - authentication
  - authorization
  - logging

# ❌ Single line — git diff ဖတ်ရခက်တယ်
features: [authentication, authorization, logging]
```

---

## 7. Checklist

### Before Committing

- [ ] yamllint pass ဖြစ်ပြီလား?
- [ ] Secrets hardcode မလုပ်ထားဘူးလား?
- [ ] Consistent indentation (2 spaces) သုံးထားလား?
- [ ] Comments ထားခဲ့ပြီလား?
- [ ] `safe_load` သုံးထားလား?

### Before Deploying

- [ ] Schema validation pass ဖြစ်ပြီလား?
- [ ] Environment-specific values စစ်ပြီးပြီလား?
- [ ] Resource limits သတ်မှတ်ပြီးပြီလား?
- [ ] Health checks ထားပြီးပြီလား?

---

## Quick Reference Card

```yaml
# YAML Cheat Sheet

# Scalars
string: "hello"
number: 42
float: 3.14
boolean: true
null: null

# Collections
list:
  - item1
  - item2
map:
  key: value

# Multiline
literal: |
  preserves
  newlines
folded: >
  folds into
  single line

# References
anchor: &name value
alias: *name
merge:
  <<: *name

# Multi-document
---
document: 1
---
document: 2

# Tags
typed: !!str 42
custom: !MyType {data: value}
```

---

🎓 **Congratulations!** YAML Learning Path ပြီးပါပြီ။

နောက်ထပ် လေ့လာလိုပါက:
- https://yaml.org/spec/1.2.2/ — Official Specification
- https://play.yaml.com — Interactive Playground
- https://www.yamllint.com — Online Linter
