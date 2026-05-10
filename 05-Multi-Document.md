# 05 — Multi-Document 🟡 Intermediate

> Multiple documents, Directives, Document markers

---

## 1. Document Separators

YAML file တစ်ခုထဲမှာ **document အများကြီး** ထည့်နိုင်ပါတယ်။

### Basic Multi-Document

```yaml
# Document 1
name: "First Document"
type: config
---
# Document 2
name: "Second Document"
type: data
---
# Document 3
name: "Third Document"
type: metadata
```

### Document Markers

```yaml
# Document start marker (optional for first document)
---
content: first

# Explicit document end marker
...
---
content: second
...
```

| Marker | Meaning |
|--------|---------|
| `---` | Document start |
| `...` | Document end (optional) |

---

## 2. Directives

Directives သည် YAML parser ကို **instructions ပေး**တာ ဖြစ်ပါတယ်။

### %YAML Directive

```yaml
%YAML 1.2
---
# ဒီ document ကို YAML 1.2 အနေနဲ့ parse လုပ်ပါ
name: "Config with version"
version: 1.0
```

### %TAG Directive

```yaml
%TAG ! tag:example.com,2024:
---
# အတိုကောက် tag prefix သတ်မှတ်တယ်
person: !Person
  name: "Aung Aung"

# tag:example.com,2024:Person ဆိုတဲ့ tag နဲ့ တူတူပဲ
```

### Multiple Tags

```yaml
%TAG !yaml! tag:yaml.org,2002:
%TAG !ex! tag:example.com,2024:
---
data: !yaml!int "42"
config: !ex!Config
  name: "test"
```

---

## 3. Document Types

### Bare Document (No content)

```yaml
---
# empty document — null value
---
content: "second document"
```

### Explicit vs Implicit Documents

```yaml
# Implicit first document (no --- needed)
name: "First"
age: 25
---
# Second document needs ---
name: "Second"
age: 30
```

---

## 4. Multi-Document Use Cases

### Kubernetes Manifests

```yaml
# k8s/all.yaml — multiple resources in one file
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  config.yaml: |
    server:
      port: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: app-service
spec:
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 8080
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: myapp
          image: myapp:latest
```

### Test Fixtures

```yaml
# tests/fixtures/users.yaml
---
name: "Test User 1"
email: "test1@example.com"
role: admin
---
name: "Test User 2"
email: "test2@example.com"
role: user
---
name: "Test User 3"
email: "test3@example.com"
role: guest
```

### Data Streams

```yaml
# data/events.yaml
---
event: login
timestamp: 2024-01-15T10:30:00Z
user_id: 123
---
event: page_view
timestamp: 2024-01-15T10:30:05Z
user_id: 123
path: /dashboard
---
event: logout
timestamp: 2024-01-15T10:35:00Z
user_id: 123
```

---

## 5. Parsing Multi-Document

### Python

```python
import yaml

# Multi-document parse
with open("data.yaml") as f:
    docs = list(yaml.safe_load_all(f))

for i, doc in enumerate(docs):
    print(f"Document {i}: {doc}")
```

### Go

```go
import "gopkg.in/yaml.v3"

decoder := yaml.NewDecoder(reader)
for {
    var doc map[string]interface{}
    err := decoder.Decode(&doc)
    if err == io.EOF {
        break
    }
    // process doc
}
```

### JavaScript

```javascript
import YAML from 'yaml'

const docs = YAML.parseAllDocuments(fileContent)
docs.forEach((doc, i) => {
    console.log(`Document ${i}:`, doc.toJSON())
})
```

---

## Practice Exercise

အောက်ပါ Kubernetes resources တွေကို multi-document YAML file တစ်ခုထဲမှာ ရေးပါ:
1. Namespace: `my-namespace`
2. ConfigMap: `app-config` with key `APP_ENV=production`
3. Secret: `db-secret` with key `password=supersecret`

<details>
<summary>Answer</summary>

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: my-namespace
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: my-namespace
data:
  APP_ENV: production
---
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
  namespace: my-namespace
type: Opaque
data:
  password: c3VwZXJzZWNyZXQ=   # base64 encoded
```

</details>

---

**နောက် section:** [06 — Libraries Overview](./06-Libraries-Overview.md)
