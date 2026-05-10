# 06 — Libraries Overview 🟡 Intermediate

> 42+ Programming Languages အတွက် YAML Libraries — https://yaml.org/libraries/ အပြည့်အစုံ

---

## Popular Languages အတွက် Libraries

### Python 🐍

| Library | Version | Description |
|---------|---------|-------------|
| [PyYAML](http://pyyaml.org) | YAML 1.1 | Python ရဲ့ standard YAML library; libyaml binding ပါဝင်တယ် |
| [ruamel.yaml](https://pypi.python.org/pypi/ruamel.yaml) | YAML 1.2 | PyYAML ရဲ့ update version; comments round-trip ရတယ် |
| [strictyaml](https://pypi.org/project/strictyaml/) | YAML subset | Restricted subset — validation ပိုကောင်းတယ် |
| [YAMLStar](https://pypi.org/project/yamlstar/) | YAML 1.2 | YAML 1.2 loader |
| [YAMLScript](https://pypi.org/project/yamlscript/) | YAML loader | YAMLScript YAML loader |

```python
# PyYAML သုံးနည်း
import yaml

# Load
data = yaml.safe_load("""
server:
  host: localhost
  port: 8080
""")

# Dump
print(yaml.dump(data, default_flow_style=False))
```

### JavaScript / TypeScript 🟨

| Library | Version | Description |
|---------|---------|-------------|
| [yaml](https://github.com/eemeli/yaml) | YAML 1.2, 1.1 | Modern JS/TS parser + stringifier |
| [js-yaml](https://github.com/nodeca/js-yaml) | YAML 1.1 | PyYAML ရဲ့ JavaScript port |
| [YAMLStar](https://www.npmjs.com/package/yamlstar) | YAML 1.2 | YAML 1.2 loader |
| [YAMLScript](https://www.npmjs.com/package/@yaml/yamlscript) | YAML loader | YAMLScript YAML loader |

```javascript
// yaml package သုံးနည်း
import { parse, stringify } from 'yaml'

const data = parse(`
server:
  host: localhost
  port: 8080
`)

console.log(stringify(data))
```

### Go 🐹

| Library | Version | Description |
|---------|---------|-------------|
| [Go-yaml](https://github.com/yaml/go-yaml) | YAML | Go language အတွက် official YAML support |
| [Go-gypsy](https://github.com/kylelemons/go-gypsy) | Simplified | Simplified YAML parser |
| [goccy/go-yaml](https://github.com/goccy/go-yaml) | YAML 1.2 | Pure Go YAML 1.2 implementation |
| [YAMLStar](https://github.com/yaml/yyamlstar-go) | YAML 1.2 | YAML 1.2 loader |

```go
// go-yaml သုံးနည်း
import "gopkg.in/yaml.v3"

type Config struct {
    Server struct {
        Host string `yaml:"host"`
        Port int    `yaml:"port"`
    } `yaml:"server"`
}

var config Config
err := yaml.Unmarshal(data, &config)
```

### Rust 🦀

| Library | Version | Description |
|---------|---------|-------------|
| [yaml-serde](https://github.com/yaml/yaml-serde) | YAML | Rust language အတွက် YAML framework |
| [yaml-rust2](https://github.com/Ethiraric/yaml-rust2) | YAML 1.2 | Pure Rust YAML 1.2 (actively maintained) |
| [saphyr](https://github.com/saphyr-rs/saphyr) | YAML | Modern Rust YAML crates |
| [serde-saphyr](https://github.com/bourumir-wyngs/serde-saphyr) | YAML | Panic-free, unsafe-free serde support |
| [YAMLStar](https://crates.io/crates/yamlstar) | YAML 1.2 | YAML 1.2 loader |

### Java ☕

| Library | Version | Description |
|---------|---------|-------------|
| [SnakeYAML Engine](https://bitbucket.org/snakeyaml/snakeyaml-engine) | YAML 1.2 | Java 8+ |
| [SnakeYAML](https://bitbucket.org/snakeyaml/snakeyaml) | YAML 1.1 | Java 5+ |
| [YamlBeans](https://github.com/EsotericSoftware/yamlbeans) | YAML 1.0/1.1 | JavaBeans serialization |
| [eo-yaml](https://github.com/decorators-squad/eo-yaml) | YAML 1.2 | Java 8 Module (Java 9+) |

### C / C++ ⚙️

| Library | Version | Description |
|---------|---------|-------------|
| [libyaml](http://pyyaml.org/wiki/LibYAML) | YAML 1.1 | Fast C implementation (many bindings based on this) |
| [libfyaml](https://github.com/pantoniou/libfyaml) | YAML 1.2 | Pure C YAML 1.2 processor |
| [rapidyaml](https://github.com/biojppm/rapidyaml) | YAML | Fast C++ parser and emitter |
| [yaml-cpp](https://github.com/jbeder/yaml-cpp/) | YAML 1.2 | C++ YAML 1.2 implementation |
| [libcyaml](https://github.com/tlsa/libcyaml) | YAML | C data de/serialization (uses libyaml) |

---

## Full Language List (42+ Languages)

### Systems Languages
- **Ada** — [AdaYaml](https://github.com/yaml/AdaYaml) (YAML 1.3 experimental)
- **C/C++** — libyaml, libfyaml, rapidyaml, yaml-cpp, libcyaml
- **D** — [D-YAML](https://github.com/dlang-community/D-YAML)
- **Fortran** — [yaFyaml](https://github.com/Goddard-Fortran-Ecosystem/yaFyaml), YAMLStar
- **Nim** — [NimYAML](https://nimyaml.org)
- **Zig** — [zig-yaml](https://github.com/kubkon/zig-yaml), [ymlz](https://github.com/pwbh/ymlz)
- **V** — [yaml](https://github.com/prantlf/v-yaml)

### JVM Languages
- **Java** — SnakeYAML, SnakeYAML Engine, YamlBeans, eo-yaml, Chronicle-Wire, YAMLStar
- **Kotlin** — [kaml](https://github.com/charleskorn/kaml), [yamlkt](https://github.com/Him188/yamlkt), [Hoplite](https://github.com/sksamuel/hoplite)
- **Scala** — [circe-yaml](https://github.com/circe/circe-yaml)
- **Groovy** — [YamlSlurper](https://groovy-lang.org/processing-yaml.html)
- **Clojure** — clj-yaml, YAMLStar, YAMLScript

### .NET Languages
- **C#** — [YamlDotNet](https://github.com/aaubry/YamlDotNet), yaml-net, Legivel, YAMLStar, YAMLScript
- **F#** — [Legivel](https://github.com/fjoppe/Legivel)
- **PowerShell** — [powershell-yaml](https://github.com/cloudbase/powershell-yaml)

### Scripting Languages
- **Python** — PyYAML, ruamel.yaml, strictyaml, YAMLStar, YAMLScript
- **JavaScript** — yaml, js-yaml, YAMLStar, YAMLScript
- **TypeScript** — yaml, js-yaml, yaml-thom
- **Ruby** — [psych](http://github.com/tenderlove/psych), YAMLScript
- **PHP** — Symfony Yaml, php-yaml, syck, spyc, YAMLScript
- **Lua** — [LuaYAML](https://github.com/arcapos/luayaml), YAMLScript
- **Perl** — YAML::XS, YAML::PP, YAML::Syck, YAML::Tiny, YAML, YAMLStar, YAMLScript

### Functional Languages
- **Haskell** — HsYAML, YamlReference, yaml, YAMLScript
- **Erlang** — [yamerl](https://github.com/yakaz/yamerl), erl-yaml
- **Elixir** — [yaml-elixir](https://github.com/KamilLelonek/yaml-elixir)
- **OCaml** — ocaml-yaml, ocaml-syck
- **Raku** — YAMLish, YAML::Parser::LibYAML, YAMLScript
- **Common Lisp** — [cl-yaml](https://github.com/eudoxia0/cl-yaml)
- **Scheme** — [guile-libyaml](https://github.com/mwette/guile-libyaml)

### Mobile Languages
- **Swift** — [Yams](https://github.com/jpsim/Yams)
- **Objective-C** — YAML.framework, YAML4ObjC
- **Dart** — [yaml](https://pub.dev/packages/yaml)
- **Kotlin Multiplatform** — yamlkt

### Other Languages
- **R** — [R YAML](https://github.com/viking/r-yaml)
- **Julia** — YAMLScript
- **Crystal** — YAML (standard library), YAMLScript
- **MATLAB** — [jsonlab](https://github.com/NeuroJSON/jsonlab)
- **Shell** — [parse_yaml](https://github.com/mrbaseman/parse_yaml), [shyaml](https://pypi.org/project/shyaml/)
- **Tcl** — yaml (tcllib)
- **Vim** — yamlvim
- **Typst** — yaml (built-in)

---

## Library Selection Guide

### ဘယ် library ကို ရွေးသင့်လဲ?

| Language | Recommended | Alternative |
|----------|------------|-------------|
| Python | ruamel.yaml (YAML 1.2) | PyYAML (YAML 1.1) |
| JavaScript | yaml (eemeli) | js-yaml |
| Go | goccy/go-yaml | go-yaml |
| Java | SnakeYAML Engine | SnakeYAML |
| Rust | yaml-rust2 | saphyr |
| C | libfyaml | libyaml |
| C++ | rapidyaml | yaml-cpp |

---

**နောက် section:** [07 — Serialization & Deserialization](./07-Serialization-Deserialization.md)
