### Tools
To get started you need the following tools
- JDK 7
- One of the following IDEs: IntelliJ IDEA, Android Studio, Eclipse or NetBeans
- Gradle
- Git

### Getting the sources
If you just want to experimanet with the sources all you have to do is clone the repository:

`git clone https://github.com/mbrlabs/Mundus.git`

If you want to contribute to the project you have to follow this [this guide](https://github.com/mbrlabs/Mundus/wiki/Contributing).

### Building from the command line
Gradle is used as build tool. You should always use the Gradle wrapper, which is included in the project.

#### Editor
To build and run the editor execute this command from source directory: 

`./gradlew editor:run`  

If you want to build en executable jar file, do this: 

`./gradlew editor:distEditor`

You will find the jar in editor/build/libs/

#### LibGDX Runtime
To build the libGDX runtime do this: 

`./gradlew editor:distRuntime`  

You will find the jar in libgdx-runtime/build/libs
