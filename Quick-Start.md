## Binaries

#### .NET

Binary releases are [available on NuGet](https://www.nuget.org/packages/CesiumLanguageWriter/), or on the [releases page](https://github.com/AnalyticalGraphicsInc/czml-writer/releases).

#### Java

Binary releases are available for download on the [releases page](https://github.com/AnalyticalGraphicsInc/czml-writer/releases).

## Building from source 

#### .NET

Using Visual Studio 2022:
* Open `DotNet\CesiumLanguageWriter.sln`
* Build the solution.
* Run unit tests in the `CesiumLanguageWriterTests` project using [NUnit](http://www.nunit.org/)

#### Java:

* In [IntelliJ IDEA](https://www.jetbrains.com/idea/):
  * File - Import - General - Existing Projects into Workspace
  * Open the project using directory: `\czml-writer\Java`
* Build the projects:
  * Build - Build Project
* Run the unit tests:
  * In the Project view, right-click the `CesiumLanguageWriterTests` project and select Run 'All Tests'.

Or using [Gradle](https://gradle.org/):
  * `gradlew build`