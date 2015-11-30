### Indentation

#### Right margin(column limit) is __140__ characters

If code exceeds margin it must be divided on [multiple lines]().

__Exceptions from this rule:__
* [Package statement]() must be declared in a single line
* Each [import statement]() must be declared in a single line
* Any information in [comment]() which is important in original view such as _bash command_ (which may be copied) also may be declared in one line

#### Block indentation is +4 spaces
Each new code block must be indented with +4 spaces, after block ends indent must be returned to previous position.

Note that tab character must not be used for indentation according to [this rule]()


### One statement per one line

Each statement must be followed by line break.

```java
// Good
i++;
j++;
```

```java
// Not allowed, 2 statements in a single line
i++; j++;
```

### Braces

#### Non-empty blocks

For statements <code>if</code>, <code>else</code>, <code>for</code>, <code>do</code>, <code>while</code> braces must be used even when block contains an empty body or a single statement.

For all _non-empty_ blocks __Egyptian style__ must be used:

* No line break before the opening brace
* Line break after the opening brace
* Line break before the closing brace
* Line break after the closing brace when this brace terminates statement

```java

public class Example {

    public static void main(String[] args) {
        if (isOkay()) {
            doSomething();
        } else {
            doSomethingElse();
        }
    }
}
```


#### Empty blocks

Empty block may be immediately closed after it is opened, when this block
is related to constructor, method or anonymous class declaration.

```java
private Constants() {}
```

```java
public void doNothing() {}
```

```java
Type type = new TypeToken<List<String>>() {}.getType();
```


### Blank lines

#### Single blank line:

* Between class members: fields, methods, constructors, nested classes,
initializers except of logical groupings of fields
* _Optional:_ between logical groupings of statements
* _Optional:_ before the first member or after the last member of the class
* As required by this document(i.e. [import statements](), [package declaration]())

#### Multiple blank lines:

Multiple blank lines are not required.


### Line wrapping

Almost always you have several ways to wrap the code, there is no any algorithm
which will tell you what exactly to do, but still you must follow some basic rules:

##### Constructor or method name is always attached to the _left open parenthesis_<code>(</code>

```java
// Good
public static void doSomething(double arg1,
                               double arg2,
                               double arg3,
                               double arg4,
                               double arg5,
                               double arg6) {
    //...
}
```

```java
// Not Allowed, left open parenthesis is not attached to the constructors name
public static void doSomething
                   (double arg1,
                    double arg2,
                    double arg3,
                    double arg4,
                    double arg5,
                    double arg6) {
    //...
}
```


##### Comma <code>,</code> is always attached to the related statement

```java
// Good
void doSomeStuff() throws Exception1, Exception2, Exception3 {
    //...
}
```

```java
// Not allowed, comma should be attached to the related statement
// but there are spaces before related statements and the comas
void doSomeStuff() throws Exception1 , Exception2 , Exception3 {
    //...
}
```

```java
// Not allowed, comma should be attached to the related statement
// but there are line breaks before the related statements and the comas
void doSomeStuff() throws Exception1
                          ,Exception2
                          ,Exception3 {
    //...
}
```

##### For _dot_ `.` separator break always comes before the symbol:

```java
// Good
workspaces.stream()
          .map(this::asDto)
          .collect(toList());
```

```java
// Not allowed, break should go before the '.'
workspaces.stream().
           map.
           collect(toList());
```


##### For _assignment_ operator the break comes after the symbol

```java
Element project =
    createElement("project",
                  createElement("parent",
                                createElement("groupId", "com.codenvy")));
```

##### For any other operator the break comes before the symbol

```java
return Objects.equals(owner, other.owner)
       && Objects.equals(id, other.id)
       && Objects.equals(name, other.name)
       && Objects.equals(defaultEnvName, other.defaultEnvName)
       && Objects.equals(status, other.status)
       && isTemporary == other.isTemporary
       && commands.equals(other.commands)
       && environments.equals(other.environments)
       && projects.equals(other.projects)
       && attributes.equals(other.attributes);
```

```java
try {
    doSomeStuff();
} catch (IOException
         | ConflictException
         | NotFoundException
         | ForbiddenException
         | ServerException ex) {
    handle(ex);
}
```

### Spaces

* Before open parentheses <code>(</code> for any of keywords <code>if</code>, <code>else</code>, <code>for</code>, <code>while</code>, <code>switch</code>, <code>try</code>, <code>catch</code>, <code>synchronized</code>
* Around operators
    * Assignment operators <code>=</code>, <code>&=</code>, ...
    * Logical operators <code>&&</code>, <code>||</code>
    * Equality and relational operators <code>==</code>, <code>></code>, <code><=</code>, ...
    * Binary operators <code>&</code>, <code>|</code>, <code>^</code>
    * Additive operators <code>+</code>, <code>-</code>
    * Multiplicative operators <code>* </code>, <code>/</code>, <code>%</code>
    * Shift operators <code><<</code>, <code>>></code>, <code>>>></code>
    * Lambda arrow <code>-></code>

* Before left brace <code>{</code>
    * After class declaration
    ```java
    public class Example {
    ```

    * After method declaration

    ```java
    public void doSomeStuff() {
    ```

    * Before left brace which goes after any of keywords <code>if</code>, <code>else</code>, <code>for</code>, <code>while</code>, <code>do</code>, <code>switch</code>, <code>try</code>, <code>catch</code>, <code>finally</code>, <code>synchronized</code>

* Before any of keywords <code>else</code>, <code>while</code> (when it used with <code>do</code>), <code>catch</code>, <code>finally</code>

* In ternary operator <code>?:</code>
    * Before <code>?</code>
    * After <code>?</code>
    * Before <code>:</code>
    * After <code>:</code>

```java
int value = (x < y) ? -1 : 1;
```

* After comma <code>,</code> or semicolon <code>;</code>(for loop)

```java
Map<String, String> map = new HashMap<>();
```

```java
for (int i = 0; i < count; i++) {
    //..
}
```

### Alignment

#### Align when multi-line

* Throws list

```java

public void longMethodName(String arg1) throws Exception1,
                                               Exception2,
                                               Exception3,
                                               Expcetion4 {
```

* Method declaration parameters

```java
public void foo(String arg1,
                String arg2,
                String arg3,
                String arg4,
                String arg5,
                String arg6,
                String arg7) {
```

* Method call arguments

```java
String value = foo("arg1",
                   "arg2",
                   "arg3",
                   "arg4",
                   "arg5",
                   "arg6",
                   "arg7");
```

* Chained method calls

```java
Optional<MachineDto> machineDto = machines.stream()
                                          .filter(Machine::isDev)
                                          .map(this::asDto)
                                          .findFirst();
```

* Try with resources

```java
try (BufferedReader inReader = newBufferedReader(proc.getInputStream());
     BufferedReader errReader = newBufferedReader(proc.getErrorStream())) {
    //..
} catch (Exception ex) {
    handle(ex);
}
```

* Ternary operator

```java
int value = (x + y + z < 0xFFFFFF) ?
            veryLongMethodName(x, y) :
            veryLongMethodName(x + z);

```

* Array initializer

```java
int[] powerOf2 = new int[] {1 << 1,
                            1 << 2,
                            1 << 3,
                            1 << 4}
```

* Annotation parameters

```java
@Annotation(param1 = "value1",
            param2 = "value2",
            param3 = "value3",
            param4 = "value4")
public void doSomeStuff() {

```

#### Fields alignment

Horizontal alignment is not required but preferable.

```java

// Good, but requires formatting after modification
private static final Pattern WS_NAME       = Pattern.compile("\\w+");
private static final int     DEFAULT_COUNT = 10;

private final WorkspaceDao  workspaceDao;
private final MemberDao     memberDao;
private final PreferenceDao preferenceDao;

```


```java
// Also good, doesn't require formatting after modification
private static final Pattern WS_NAME = Pattern.compile("\\w+");
private static final int DEFAULT_COUNT = 10;

private final WorkspaceDao workspaceDao;
private final MemberDao memberDao;
private final PreferenceDao preferenceDao;

```

### Arrays

* Arrays may be initialized in any way

```java
int[] ints = new int[] {0xAF, 0xBF, 0xCF, 0xDF};

int[] ints2 = new int[] {0xAF,
                         0xBF,
                         0xCF,
                         0xDF};

int[] ints3 = new int[] {0xAF, 0xBF,
                         0xCF, 0xDF};
```

* Square brackets are part of the _type_ <code>int[] ints</code>
not of the variable <code>int ints[]</code>

### Switch statement

* Each <code>case</code> statement ends either with <code>break</code>, <code>return</code>, <code>continue</code>,
<code>throw</code> statement or _fall throught_ comment(when <code>case</code> is non-empty)
* <code>default</code> statement is always present even when it is empty

```java
switch (line) {
    case "-f":
    case "--force":
        doForceAction();
        break;
    case "--verbose-out":
        setVerboseOutput(true);
        // fall throught
    case "--out":
        doOutput();
        break;
    default:
        //nothing to do
}
```

### Annotations

* Annotation which is applied not on the method argument always
comes in a new line

```java

@Path("/workspace")
public class WorkspaceService {
```

```java
@GET
@Path("/workspaces")
@Produces("application/json")
public String getWorkspaces() {
```

```java
@Override
public int hashCode() {
```

```java

@Inject
@Named("property")
private String property;
```

```java
@SuppressWarnings("unchecked")
List<String> list = getNames();
```

* Annotation(s) applied on method argument preferable used in the same line as argument

```java
public List<Workspace> getWorkspaces(@PathParam("owner") String owner) {
```

```java
public void doSomeStuff(@NotNull String argument) {
```

```java
public List<Workspace> getWorkspaces(@Req @QueryParam("limit") int limit) {
```

```java
//one line annotations definition exceeds right margin
//in this case it should be defined in multi-lines
//and aligned with argument type
public List<Workspace> getWorkspaces(@ApiParam("workspaces limitation")
                                     @DefaultValue("30")
                                     @QueryParam("limit")
                                     int limit) {
```

### Modifiers order

The following modifiers order is required:

* Access modifier <code>public</code>, <code>protected</code>,<code>private</code>
* <code>static</code>
* <code>default</code>
* <code>final</code>
* <code>synchronized</code>
* <code>volatile</code>
* <code>transient</code>
* <code>native</code>
* <code>abstract</code>
* <code>strictfp</code>

You should not write modifier when it is implicitly defined,
for example interface methods are <code>public</code> & <code>abstract</code> by default.

### Javadoc

#### Generally

* Short javadoc may be defined in one line

```java
/** Returns identifier of user which is currently logged */
public String getUserId() {
```

* <code>@param</code>, <code>@return</code>, <code>@throws</code> or
<code>@deprecated</code> must not be appeared without of description

* <code>@param</code> and <code>@throws</code> description must be defined
in a new line and aligned with other descriptions

```java
/**
 * Gets list of workspaces owned by given user.
 *
 * @param owner
 *         workspace owner identifier
 * @return the list of workspaces, never null
 * @throws ServerException
 *         when any server error occurs
 */
 List<Workspace> getWorkspaces(String owner) throws ServerException;
```

#### Paragraphs

* Empty line appears before paragraph
* Paragraph starts with paragraph identifier `<p>` without any additional spaces

```java
/**
 * Starts {@link Workspace workspace} with given environment.
 *
 * <p>Starts all machines in certain starting from dev-machine
 *
 * @param workspace
 *         workspace which is going to be started
 * @param envName
 *         environment name or null, when default one should be used
 */
 public void start(Workspace workspace, String envName) {
```

#### At-clauses order

The following order is required for standard at-clauses:

* `@param`
* `@return`
* `@throws`
* `@deprecated`

### Numeric literals

For <code>long</code>, <code>float</code>, <code>double</code>
literals uppercase suffix must be used

```java
long longValue = 123L;
float floatValue = 0.25F;
double doubleValue = 0.25D;
```
