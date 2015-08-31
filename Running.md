To run the tool you need Java (1.7 or above). Any Operating System should do.

EpubCheck is a command line tool, all detected errors are simply printed to `stderr` output stream

_There's no native GUI – however, there are some thirdparty apps offering a GUI. See the [[GUI wiki page|GUI]] for further details._


## Running from the command line 

### Validating a packaged EPUB

```
java -jar epubcheck-3.0.1.jar file.epub
```

### Specifying a validation profile

It is possible to specify a validation profile to validate an EPUB (or single file thereof) against a specific IDPF specification.

```
java -jar epubcheck-3.0.1.jar file.epub -profile PROFILE
```

Current profiles include:

* **`default`**: the default validation profile
* **`dict`**: validates against the [EPUB Dictionaries and Glossaries](http://www.idpf.org/epub/dict/epub-dict.html) specification
* **`edupub`**: validates against the [EDUPUB Profile](http://www.idpf.org/epub/profiles/edu/spec/)
* **`idx`**: validates against the [EPUB Indexes](http://www.idpf.org/epub/idx/epub-indexes.html) specification
* **`preview`**: validates against the [EPUB Previews](http://www.idpf.org/epub/previews/) specification

Note: In most cases, it is not required to specify the validation profile explicitly, as it will automatically be set according to `dc:type` metadata in the Publication. Setting the profile explicitly can be useful to detect when such `dc:type` metadata is missing, or to validate single files (see next section).

### Validating a single file

```
java -jar epubcheck-3.0.1.jar singleFile -mode MODE -v VERSION -profile PROFILE
```

 * **MODE** must be one of the following:
  * **`opf`** for package document validation;
  * **`nav`** for navigation document validation (available only for version 3.0);
  * **`mo`** for media overlay validation (available only for version 3.0);
  * **`xhtml`**;
  * **`svg`**;
  * _**`exp`** for Expanded EPUB validation (see the next section)_

 * **VERSION** must be one of
  * `2.0`
  * `3.0`

 * **PROFILE** is optional (see the previous section).

_Note that when validating a single file, only a subset of the available tests is run. Also, when validating a full EPUB, both mode and version are ignored._

### Validating an "expanded" (i.e. unzipped) EPUB

```
java -jar epubcheck-3.0.1.jar folder/ -mode exp [-save]
```

When using expanded mode, there's an optional flag `-save` to save the created archive upon validation.

### Additional flags

 * `-out file.xml` outputs an assessment XML document
 * `-quiet` or `-q` outputs only if there is any warning or error
 * `-help`, `--help` or `-?` displays a help message