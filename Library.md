# Using EpubCheck as a library 

## Usage

You can use EpubCheck as a library in your Java application. EpubCheck public interfaces can be found in the `com.adobe.epubcheck.api` package. The `EpubCheck` class can be used to instantiate a validation engine. Use one of its constructors and then call `validate()` method.

__Basic example__ (snippet):

```java
File epubFile = new File("/path/to/your/epub/file.epub");

// simple constructor; errors are printed on stderr stream
EpubCheck epubcheck = new EpubCheck(epubFile);

// validate() returns true if no errors or warnings are found
Boolean result = epubcheck.validate();
```

*`Report`* is an interface that you can implement to get a list of the errors and warnings reported by the validation engine (instead of the error list being printed out on `stderr`). See also how to [customize the validation report](Extraction#Customizing-the-Report).

Regular `.jar` download contains all you need to use EpubCheck as a library.


## Dependency Information

EpubCheck `jar` releases are available in the [Maven Central Repository](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22epubcheck%22).

To use it as a library in a Java project, use the dependency information matching your build tool

### Apache Maven

```xml
<dependency>
    <groupId>org.idpf</groupId>
    <artifactId>epubcheck</artifactId>
    <version>3.0.1</version>
</dependency>
```

### Apache Buildr

```
'org.idpf:epubcheck:jar:3.0.1'
```

### Apache Ivy

```xml
<dependency org="org.idpf" name="epubcheck" rev="3.0.1" />
```

### Gradle

```groovy
compile group: 'org.idpf', name: 'epubcheck', version: '3.0.1'
```

### Grails

```groovy
compile 'org.idpf:epubcheck:3.0.1'
```

### Scala SBT

```scala
libraryDependencies += "org.idpf" % "epubcheck" % "3.0.1"
```
