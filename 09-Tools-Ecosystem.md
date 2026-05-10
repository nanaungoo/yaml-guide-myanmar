# 09 — Tools & Ecosystem 🔴 Advanced

> Validators, Linters, Converters, Editors — YAML tools အပြည့်အစုံ

---

## 1. Validators

### Online Validators

| Tool | URL | Description |
|------|-----|-------------|
| YAML Lint | https://www.yamllint.com/ | Basic YAML validation |
| YAML Validator | https://codebeautify.org/yaml-validator | Syntax checking |
| Play YAML | https://play.yaml.com | Interactive playground |

### CLI Validators

```bash
# yamllint — Python-based linter
pip install yamllint
yamllint config.yaml

# yaml-lint — Node.js
npm install -g yaml-lint
yaml-lint config.yaml

# kubectl (Kubernetes YAML)
kubectl apply --dry-run=client -f deployment.yaml
```

---

## 2. Linters

### yamllint

```yaml
# .yamllint.yaml
---
extends: default

rules:
  line-length:
    max: 120
    allow-non-breakable-words: true
  indentation:
    spaces: 2
    indent-sequences: true
  truthy:
    check-keys: false
  comments:
    min-spaces-from-content: 1
  document-start: disable
  braces:
    min-spaces-inside: 0
    max-spaces-inside: 1
```

```bash
# သုံးနည်း
yamllint .                    # ပါဝင်သမျှ yaml files အားလုံး
yamllint -c .yamllint.yaml .  # custom config နဲ့
yamllint -f github .          # GitHub annotations format
```

### pre-commit hooks

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: check-yaml
        args: [--allow-multiple-documents]
      - id: end-of-file-fixer
      - id: trailing-whitespace

  - repo: https://github.com/adrienverge/yamllint
    rev: v1.33.0
    hooks:
      - id: yamllint
        args: [-c, .yamllint.yaml]
```

---

## 3. Converters

### YAML ↔ JSON

```bash
# yaml2json (Python)
python -c "import yaml, json; print(json.dumps(yaml.safe_load(open('f.yaml')), indent=2))"

# json2yaml (Python)
python -c "import yaml, json; print(yaml.dump(json.load(open('f.json')), default_flow_style=False))"

# yq — အကောင်းဆုံး tool
yq -o=json file.yaml        # YAML → JSON
yq -o=yaml file.json        # JSON → YAML
```

### YAML ↔ TOML

```bash
# remarshal
pip install remarshal
remarshal -if yaml -of toml input.yaml > output.toml
remarshal -if toml -of yaml input.toml > output.toml
```

### YAML ↔ XML

```bash
# yq နဲ့
yq -o=xml file.yaml
```

---

## 4. Query & Transform Tools

### yq — YAML processor (jq for YAML)

```bash
# Install
# Linux/macOS
wget https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64 -O /usr/bin/yq
chmod +x /usr/bin/yq

# Read values
yq '.server.host' config.yaml
yq '.databases[0].name' config.yaml

# Set values
yq -i '.server.port = 9090' config.yaml

# Delete keys
yq -i 'del(.server.ssl)' config.yaml

# Merge files
yq '. * load("override.yaml")' base.yaml

# Multi-document
yq 'select(.kind == "Deployment")' k8s.yaml

# Convert
yq -o=json config.yaml
yq -o=props config.yaml
```

### jq (for JSON, works with yq pipeline)

```bash
yq -o=json config.yaml | jq '.server'
```

---

## 5. Editor Support

### VS Code Extensions

| Extension | Features |
|-----------|----------|
| **YAML** (Red Hat) | Schema validation, autocomplete, hover docs |
| **YAML Sort** | Sort keys, format |
| **Even Better TOML** | YAML + TOML support |
| **Kubernetes** | K8s YAML support |

### VS Code Settings

```json
{
  "yaml.schemas": {
    "kubernetes": ["*.yaml"],
    "https://json.schemastore.org/docker-compose.json": "docker-compose*.yaml",
    "https://json.schemastore.org/github-workflow.json": ".github/workflows/*.yaml"
  },
  "yaml.format.enable": true,
  "yaml.validate": true
}
```

### Vim/Neovim

```vim
" vim-yaml plugin
Plug 'stephpy/vim-yaml'

" LSP support
Plug 'neovim/nvim-lspconfig'
" + yaml-language-server
```

### JetBrains IDEs

- Built-in YAML support
- Schema detection
- Code completion
- Refactoring support

---

## 6. Schema Validation

### JSON Schema for YAML

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["server", "database"],
  "properties": {
    "server": {
      "type": "object",
      "required": ["host", "port"],
      "properties": {
        "host": { "type": "string" },
        "port": { "type": "integer", "minimum": 1, "maximum": 65535 },
        "ssl": { "type": "boolean", "default": false }
      }
    },
    "database": {
      "type": "object",
      "required": ["driver", "host"],
      "properties": {
        "driver": { "type": "string", "enum": ["postgresql", "mysql", "sqlite"] },
        "host": { "type": "string" },
        "port": { "type": "integer" }
      }
    }
  }
}
```

### Schema Stores

| Schema | URL |
|--------|-----|
| JSON Schema Store | https://www.schemastore.org/json/ |
| Kubernetes Schemas | https://kubernetesjson-schema.dev/ |
| Docker Compose | https://raw.githubusercontent.com/compose-spec/compose-spec/master/schema/compose-spec.json |

---

## 7. YAML Processing in CI/CD

```bash
# GitHub Actions — YAML validation
- name: Validate YAML
  run: |
    pip install yamllint
    yamllint -c .yamllint.yaml .

# Update values with yq
- name: Update image tag
  run: |
    yq -i '.image.tag = "${{ github.sha }}"' helm/values.yaml
```

---

## Tool Summary Table

| Category | Tools |
|----------|-------|
| **Linting** | yamllint, yaml-lint, check-yaml |
| **Query** | yq, jq (with yq pipeline) |
| **Convert** | yq, remarshal, json-yaml |
| **Schema** | yaml-language-server, JSON Schema |
| **Editors** | VS Code, Vim, JetBrains |
| **CI/CD** | pre-commit, GitHub Actions |

---

**နောက် section:** [10 — Best Practices](./10-Best-Practices.md)
