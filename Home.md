## Dynamic Loader 
Dynamic Loader is In Memory Java Compiler and classpath loader which enables compile both java file and code string in memory and also provides support to load supportive jars in classpath which need to compile the dynamic code.

## JAVA module support 
### Version 3.0
The dynamic compiler needs java module libraries which can be export with javac params. `java.base/java.lang`is by default exposed. 
for more detail see [java.base](https://docs.oracle.com/javase/9/docs/api/java.base-summary.html) packages.
```java
   DynamicCompiler dynamicCompiler = new DynamicCompiler();
   dynamicCompiler.addOption("--add-exports", "java.base/java.net=ALL-UNNAMED"); // java.base package
   dynamicCompiler.addOption("--add-exports", "java.sql/java.sql=ALL-UNNAMED");  // java.sql package 
```

### Version 3.1
In version 3.1 `java.base/java.util` and `java.base/java.io` are also exported by default.

## Example

##### In Memory Compilation..

```java
public class SourceTest {

    @Test
    public void sourceCodeTest() throws Exception {
        
        StringBuilder sourceCode = new StringBuilder();
        sourceCode.append("package org.dvare.dynamic;\n");
        sourceCode.append("public class SourceTestClass {\n");
        sourceCode.append("   public String testMethod() { return \"inside test method\"; }");
        sourceCode.append("}");

        DynamicCompiler dynamicCompiler = new DynamicCompiler();
        dynamicCompiler.addSource("org.dvare.dynamic.SourceTestClass", sourceCode.toString());
        Map<String, Class<?>> compiled = dynamicCompiler.build();
        Class<?> aClass = compiled.get("org.dvare.dynamic.SourceTestClass");
        Assert.assertNotNull(aClass);
        Assert.assertEquals(1, aClass.getDeclaredMethods().length);
        }
    }
```