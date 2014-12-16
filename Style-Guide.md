# Philosophy

Source code should be treated as an [AST](https://en.wikipedia.org/wiki/Abstract_syntax_tree), not an array of characters. A [sufficiently advanced IDE](https://www.jetbrains.com/idea/) should handle most of the work or organizing and searching your code.

# Rules

## Whitespace

4 spaces should always be used for indentation. Do not use tabs.

There should never be no more than one consecutive blank line.

There should be a space between a controler structure keyword and any following opening parentheses.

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

Do not pull wrap the content of parentheses with spaces.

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
Do not place opening braces on a new line.

````Java
// DO NOT DO THIS
public void myMethod
{
    // do stuff
}

// DO THIS
public void myMethod {
    // do stuff
}
````

Always use braces for if-statements, even if the body is a single line.
````Java
// DO NOT DO THIS
if (condition) then
    doStuff();
};
// DO THIS
if (condition) then {
    doStuff();
};
````
## Comments

Do not use comments to separate class fields, constructors, methods, etc.

Javadoc comments should precede annotations. Annotations have alter the semantics of a class or method and should be considered part of the class or method content.

````Java
// DO NOT DO THIS
public Class MyClass {
    // fields
    private int foo;
    private String bar;
    private long baz;
    
    // Constructor
    public MyClass() {
    
    };

    // Setters and Getters
    [. . .]
}
````

## Naming

Package names should begin with `com.dharmab` and should be in lowercase. (`com.dharmab.mypackage`)

Use PascalCase for class and interface names.
Use camelCase for variable and method names.
Use ALL_CAPS_WITH_UNDERSCORES for constants.

Member variables are not treated differently from normal variables for purposes of naming. Use your editor’s syntax highlighting to make them stand out. Only use the `this` keyword  where it is explicitly required. In all other instances, refer to member variables directly.

````Java
public Class MyClass {
    private int foo;
    
    public MyClass(int foo) {
        // okay to use this.foo here because of overlapping names
        this.foo = foo;
    };

    public int getFoo() {
        // do not use this.foo where it is no required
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
````

Unfortunately this is not consistent across libraries (or even within the Java standard library :confused:), but at least our own code can be consistent.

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
};
request.fire(receiver);

// PREFER THIS

request.fire(new Receiver<Void> {
    @Override
    public void onSuccess(Void response) {
        doStuff();
    }
};
````

This makes it easier for readers to follow the program flow. Remember that a decent IDE will collapse the anonymous class into lambda syntax, so don't worry too much about how complex it looks when expanded.