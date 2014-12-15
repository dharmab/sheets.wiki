# Philosophy

Source code should be treated as an [AST](https://en.wikipedia.org/wiki/Abstract_syntax_tree), not an array of characters. A [sufficiently advanced IDE](https://www.jetbrains.com/idea/) should handle most of the work or organizing and searching your code.

# Rules

Follow the [Oracle Java Code Conventions](http://www.oracle.com/technetwork/java/codeconv-138413.html) except where specified in this document.

## Whitespace

4 spaces should always be used for indentation. Do not use tabs.

There should be no more than one consecutive blank line.

Do not place opening brackets on a new line.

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
## Comments

Do not use comments to separate class fields, constructors, methods, etc.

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

Member variables are not treated differently from normal variables for purposes of naming. Use your editor’s syntax highlighting to make them stand out. Only use the `this` keyword  where it is explicitly required. In all other instances, refer to member variables directly.

````Java
// DO NOT DO THIS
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
private Object HTTPRequest;
private Object studentGPA;

// DO THIS
private Object httpRequest;
private Object studentGpa;
````

Unfortunately this is not consistent across libraries (or even within the Java standard library), but at least our own code can be consistent :confused: 

