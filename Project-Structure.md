**1. Private packages[internal]**

In Go, all code stored inside a directory called internal can be imported and used only by packages stored within the same directory or one of the directories it includes. Putting code into an internal directory can ensure your code is not exported and used by external packages. This can be useful for the following different cases:

* Hide the details of the implementation from the user if some of the types of functions need to be exported.
* Ensure no external package relies on your types and functions, which you don’t want to expose widely.
* Remove possible unnecessary dependencies between the packages.
* Avoid extra refactoring and maintenance difficulties if your code is unexpectedly used by other developers/teams.

I have found it useful to use internal packages as a protection against unwanted dependencies. This plays a big role in large repositories and applications, where there is a high possibility of unexpected dependencies between the packages. Large code bases that don’t have a separation between private and public packages often suffer from an effect called spaghettification—when packages depend on each other in an uncontrolled and chaotic way.

**2. Public packages[pkg]**

There is another type of directory name with a semantic meaning in Go—a directory called pkg. It implies that it is OK to use the code from this package externally.

The pkg directory isn’t recommended officially, but it is widely used. Ironically, the Go team used this in the library code and then got rid of this pattern, while the rest of the Go community adopted it so widely that it became a common practice.

It is up to you whether you use a pkg directory in your applications. But in tandem with the internal directory, it can help to organize your code so that what is private and what is public is clear, easing the code navigation for the developers.

**3. Executable packages[cmd]**

The cmd package is commonly used in the Go community to store the code of one or multiple executable packages with a main function. This may include the code starting your application or any code for your executable tools. For a single-app directory, you can store your Go code directly in the cmd package:

cmd/
cmd/main.go

For a multi-app directory, you can include subpackages in cmd packages:

cmd/

cmd/indexer/main.go

cmd/crawler/main.go

**4. Other commonly used directories**

The following list includes some other commonly used directory or package names in the Go community:

* api: JSON schema files and definitions in various protocols, including gRPC. 
* testdata: Files containing the data used in tests.
* web: Web application components and assets.

**5. Common files**

Here is a list of common filenames, which will keep your packages consistent with the official library and lots of third-party libraries:

* main.go: A file containing the main() function
* doc.go: Package documentation (a separate file is not necessary for small packages)
* *_test.go: Test files
* README.md: A read-me file written in the Markdown language
* LICENSE: A license file, if there is one
* CONTRIBUTING.md/CONTRIBUTORS/AUTHORS: List of contributors and/or authors