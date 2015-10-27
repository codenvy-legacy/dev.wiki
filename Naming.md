#### Generally

* `A-Z`, `a-z`, `0-9` and underscore `_` may be used for name definition
* Name always starts from a letter
* Underscore appears only in [constants]()

#### Package names

Package name is written in lowercase

```java
import com.codenvy.api.workspace;
```

When 2 or more words appear it should be concatenated together

```java
// Not allowed, underscore is not used for package names
import com.codenvy.api.new_workspace;
```

```java
// Good
import com.codenvy.api.newworkspace;
```

#### Class names

Class name is written in `UpperCamelCase`, underscore must be avoided  

```java
class WorkspaceService {
```

```java
interface Mapper {
```

#### Method names

Method name is written in `lowerCamelCase`

```java
void doNothing()
```

```java
String join()
```

#### Constant names

Constant name is written in `CONSTANT_CASE` (all letters are uppercase)

```java
static final Logger LOG = LoggerFactory.getLogger(MyClass.class);
static final int DEFAULT_COUNT = 30;
static final Set<String> ROLES = unmodifiableSet("system/admin")
```

#### Non-constant field names

Non-constant field name is written in `lowerCamelCase`

```java
static final List<String> mutableList = new ArrayList<>();
static final String[] roles = new String[] {"system/admin"};

final String name;
final String email;

```

#### Parameter names

Parameter name is written in `lowerCamelCase`

```java
public void doNothing(String argument1, String secondArgument) {
```

#### Local variable names

Local variable name is written in `lowerCamelCase`

```java

final Workspace workspace = getWorkspace();
String memberRole = null;
```
