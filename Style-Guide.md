# Philosophy
Source code is read more than it is written. Code style should emphasize readability first.

Source code should be treated as an [AST](https://en.wikipedia.org/wiki/Abstract_syntax_tree), not an array of characters. A [sufficiently advanced IDE](https://www.jetbrains.com/idea/) should handle most of the work or organizing and searching your code. Style rules should make it as easy as possible for a computer to read code and reformat it to fit the user's preference.

# Rules

## Whitespace

Use 4 spaces for indentation.

> While tab indentation would be a better fit for the AST-based philosophy, they have readability problems outside of the editor. The cool thing about using tabs for indentation is that the user can set the tabs to a custom width, so no matter if they prefer 2, 3, 4, 6 or 8 spaces of indentation they can view the code however they like. However, most editors and code viewers default to displaying tabs as 8 characters wide which makes reading heavily indented Java code problematic. Also, the tab key is reserved in a web browser making it harder to write code snippets in an issue tracker, blog post, reddit comment, browser-based IDE, etc. An ideal solution would be an AST-based editor that could, for example, display two spaces when you insert an indent but write 4 spaces to the source code file. Alas, no such editor currently exists.

There should never be no more than one consecutive blank line.

There should be a space between a control structure keyword and any following opening parentheses.

````Java
// DO NOT DO THIS
if(condition) then {
    doStuff();
}

for(int i = 0; i < list.length(); i++) {
    doStuff();
}

while(conditon) {
    doStuff();
}

// DO THIS
if (condition) then { 
    doStuff();
}

for (int i = 0; i < list.length(); i++) {
    doStuff();
}

while (conditon) {
    doStuff();
}
````

Do not wrap the content of parentheses with spaces. We don't do that when writing prose ( that would look weird! ), so we don't do it when writing code either.

````Java
// DO NOT DO THIS
if ( condition ) then {
    doStuff();
}

// DO THIS
if (conditon) then {
    doStuff();
}
````

## Braces
Do not place opening braces on a new line. Indentation is adequate to indicate nesting.

```Java
// DO NOT DO THIS
public void myMethod
{
    // do stuff
}

// DO THIS
public void myMethod {
    // do stuff
}
```

Always use braces for if-statements, even if the body is a single line.

```Java
// DO NOT DO THIS
if (condition) then
    doStuff();


// DO THIS
if (condition) then {
    doStuff();
}
```
## Comments

Do not use comments to separate class fields, constructors, methods, etc.

```Java
// DO NOT DO THIS
public Class MyClass {
    // fields
    private int foo;
    private String bar;
    private long baz;
    
    // Constructor
    public MyClass() {
    
    }

    // Setters and Getters
    public void setFoo(int foo) {
        this.foo = foo;
    }
    [. . .]
}

// DO THIS
public Class MyClass {
    private int foo;
    private String bar;
    private long baz;
    
    public MyClass() {
    
    }

    public void setFoo(int foo) {
        this.foo = foo;
    }
    [. . .]
}
```

Javadoc comments should precede annotations. Annotations have alter the semantics of a class or method and should be considered part of the class or method content.

## Naming

Package names should begin with `com.dharmab` and should be in lowercase. (`com.dharmab.mypackage`)

Use PascalCase for class and interface names.
Use camelCase for variable and method names.
Use ALL_CAPS_WITH_UNDERSCORES for constants.

Member variables are not treated differently from normal variables for purposes of naming. Use your editor’s syntax highlighting to make them stand out. Only use the `this` keyword  where it is explicitly required. In all other instances, refer to member variables directly.

````Java
public Class MyClass  {
    private int foo;
    
    public MyClass(int foo) {
        // okay to use this.foo here because of overlapping names
        this.foo = foo;
    }

    public int getFoo() {
        // do not use this.foo where it is not required
        return foo;
    }
}
````

Acronyms should be treated as a word for purposes of capitalization.

```Java
// DO NOT DO THIS
Decimal studentGPA;
HTTPRequest newHTTPRequest;

// DO THIS
HttpRequest newHttpRequest;
Decimal studentGpa;
```

Unfortunately this is not consistent across libraries (or even within the Java standard library :confused:), but at least our own code can be consistent.

## Declarations

Never declare multiple variables on a single line.
```Java
// DO NOT DO THIS
int a, b;
int x, y = 3; // x is 0, not 3

// DO THIS
int a;
int b;
int x;
int y = 3;
```

## Annotations

Always use the `@Override` annotation wherever it is legal. This enable compile-time checks that can catch errors when using an override.

# Guidelines

## Line length

Consider that your fellow programmers may be using split editor layouts or portrait displays and may only  have half their screen width available. A soft limit of 80-120 characters is recommended.

## Anonymous classes

Where practical, inline anonymous classes.

````
// AVOID THIS
Receiver<Void> receiver = new Receiver<> {
    @Override
    public void onSuccess(Void response) {
        doStuff();
    }
}
request.fire(receiver);

// PREFER THIS
request.fire(new Receiver<Void> {
    @Override
    public void onSuccess(Void response) {
        doStuff();
    }
}
````

This makes it easier for readers to follow the program flow. Remember that a decent IDE will collapse the anonymous class into lambda syntax, so don't worry too much about how complex it looks when expanded.

## Increment operator

When given a choice between the pre-increment/pre-decrement and post-increment/post-decrement operators, prefer the preincrement operator. If both will work in a situation, the pre- operator is usually the more semantically accurate of the two.

```Java
int x = 0;

// Equivalent to ++x;
int preincrement() {
    x += 1;
    return x;
}

// Equivalent to x++
int postincrement() {
    int result = x;
    x += 1;
    return result;
}
```