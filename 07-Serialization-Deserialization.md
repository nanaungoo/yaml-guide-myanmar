# 07 — Serialization & Deserialization 🔴 Advanced

> Object mapping, Custom types, Type converters

---

## 1. Serialization Concepts

**Serialization** ဆိုတာ **in-memory objects ကို YAML text ပြောင်းတာ** ဖြစ်ပါတယ်။
**Deserialization** ဆိုတာ **YAML text ကို in-memory objects ပြောင်းတာ** ဖြစ်ပါတယ်။

```
In-Memory Object  →  Serialize  →  YAML Text
YAML Text  →  Deserialize  →  In-Memory Object
```

---

## 2. Python Serialization (PyYAML)

### Basic Serialization

```python
import yaml

class Server:
    def __init__(self, host, port, ssl=False):
        self.host = host
        self.port = port
        self.ssl = ssl

server = Server("localhost", 8080, ssl=True)

# Serialize
yaml_text = yaml.dump(server.__dict__, default_flow_style=False)
print(yaml_text)
# host: localhost
# port: 8080
# ssl: true

# Deserialize
data = yaml.safe_load(yaml_text)
server = Server(**data)
```

### Custom Representer (Object → YAML)

```python
import yaml

class User:
    def __init__(self, name, email, role):
        self.name = name
        self.email = email
        self.role = role

def user_representer(dumper, user):
    return dumper.represent_mapping('!User', {
        'name': user.name,
        'email': user.email,
        'role': user.role
    })

yaml.add_representer(User, user_representer)

user = User("Aung Aung", "aung@example.com", "admin")
print(yaml.dump(user))
# !User
# email: aung@example.com
# name: Aung Aung
# role: admin
```

### Custom Constructor (YAML → Object)

```python
import yaml

class User:
    def __init__(self, name, email, role):
        self.name = name
        self.email = email
        self.role = role

def user_constructor(loader, node):
    data = loader.construct_mapping(node)
    return User(data['name'], data['email'], data['role'])

yaml.add_constructor('!User', user_constructor)

yaml_text = """
!User
name: Hla Hla
email: hla@example.com
role: user
"""

user = yaml.load(yaml_text, Loader=yaml.FullLoader)
print(user.name)  # Hla Hla
```

---

## 3. Go Serialization (go-yaml)

### Struct Tags

```go
package main

import (
    "fmt"
    "gopkg.in/yaml.v3"
)

type Config struct {
    Server ServerConfig `yaml:"server"`
    Database DBConfig   `yaml:"database"`
}

type ServerConfig struct {
    Host    string `yaml:"host"`
    Port    int    `yaml:"port"`
    Timeout int    `yaml:"timeout,omitempty"` // empty = omit
}

type DBConfig struct {
    Driver   string `yaml:"driver"`
    Host     string `yaml:"host"`
    Port     int    `yaml:"port"`
    Username string `yaml:"username"`
    Password string `yaml:"password"`
}

func main() {
    // Deserialize
    yamlData := `
server:
  host: localhost
  port: 8080
database:
  driver: postgres
  host: db.example.com
  port: 5432
  username: admin
  password: secret
`
    var config Config
    yaml.Unmarshal([]byte(yamlData), &config)

    // Serialize
    output, _ := yaml.Marshal(&config)
    fmt.Println(string(output))
}
```

---

## 4. JavaScript/TypeScript Serialization

### yaml package

```typescript
import { parse, stringify, Schema } from 'yaml'

// Custom type handling
class User {
    name: string
    email: string
    constructor(name: string, email: string) {
        this.name = name
        this.email = email
    }
}

// Parse with custom types
const yaml = `
!User
name: Aung Aung
email: aung@example.com
`

const doc = parse(yaml, {
    customTags: [{
        tag: '!User',
        resolve: (doc, cst) => new User(cst.name, cst.email)
    }]
})
```

---

## 5. Rust Serialization (serde + yaml-rust2)

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
struct Config {
    server: Server,
    database: Database,
}

#[derive(Debug, Serialize, Deserialize)]
struct Server {
    host: String,
    port: u16,
    #[serde(default)]
    ssl: bool,
}

#[derive(Debug, Serialize, Deserialize)]
struct Database {
    driver: String,
    host: String,
    port: u16,
    username: String,
    password: String,
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let yaml = r#"
server:
  host: localhost
  port: 8080
database:
  driver: postgres
  host: db.example.com
  port: 5432
  username: admin
  password: secret
"#;

    let config: Config = serde_yaml::from_str(yaml)?;
    println!("{:#?}", config);

    let output = serde_yaml::to_string(&config)?;
    println!("{}", output);

    Ok(())
}
```

---

## 6. Java Serialization (SnakeYAML)

```java
import org.yaml.snakeyaml.Yaml;
import org.yaml.snakeyaml.constructor.Constructor;

public class Config {
    private String host;
    private int port;
    private boolean ssl;

    // getters and setters
}

// Deserialize
Yaml yaml = new Yaml(new Constructor(Config.class));
Config config = yaml.load(inputStream);

// Serialize
Yaml yaml = new Yaml();
String output = yaml.dump(config);
```

---

## 7. Handling Edge Cases

### Unknown Keys

```python
# Python — strictyaml
from strictyaml import load, Map, Str, Int

schema = Map({
    "name": Str(),
    "age": Int(),
})

# Unknown keys ကို reject လုပ်မယ်
data = load(yaml_text, schema)
```

```go
// Go — DisallowUnknownFields
decoder := yaml.NewDecoder(reader)
decoder.KnownFields(true) // unknown fields error ပြမယ်
```

### Default Values

```go
// Go — omitempty tag
type Config struct {
    Timeout int `yaml:"timeout,omitempty"`
    Retries int `yaml:"retries,omitempty"`
}
```

### Custom Validators

```python
# Python — custom validation
def validate_config(data):
    if 'server' not in data:
        raise ValueError("Missing 'server' section")
    if not isinstance(data['server']['port'], int):
        raise ValueError("Port must be integer")
    if not 1 <= data['server']['port'] <= 65535:
        raise ValueError("Port must be 1-65535")
```

---

## Practice Exercise

အောက်ပါ Python class အတွက် YAML serialization/deserialization ရေးပါ:

```python
class Database:
    def __init__(self, host, port, credentials):
        self.host = host
        self.port = port
        self.credentials = credentials  # dict

class Config:
    def __init__(self, app_name, databases):
        self.app_name = app_name
        self.databases = databases  # list of Database
```

<details>
<summary>Answer</summary>

```python
import yaml

# Serialize
config = Config("MyApp", [
    Database("db1.example.com", 5432, {"user": "admin", "pass": "s3cret"}),
    Database("db2.example.com", 5432, {"user": "reader", "pass": "readonly"})
])

def config_representer(dumper, obj):
    return dumper.represent_mapping('!Config', {
        'app_name': obj.app_name,
        'databases': obj.databases
    })

def db_representer(dumper, obj):
    return dumper.represent_mapping('!Database', {
        'host': obj.host,
        'port': obj.port,
        'credentials': obj.credentials
    })

yaml.add_representer(Config, config_representer)
yaml.add_representer(Database, db_representer)

print(yaml.dump(config))
```

</details>

---

**နောက် section:** [08 — Real-World Patterns](./08-Real-World-Patterns.md)
