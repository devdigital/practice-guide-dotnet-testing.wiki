### Postfix your Unit Test Project Names with .UnitTests

    You should postfix any unit test project name with .UnitTests

*Why?*

Using an explicit `.UnitTests` name at the end of your unit test Visual Studio projects/assemblies ensures that developers know the appropriate location for their quick running unit tests.

It also allows you to easily identify the unit test projects to execute during a commit build. If test projects contained a mixture of unit and integration tests, it would be harder to differentiate between them to determine which to run on commit builds, and which tests to only run during a nightly build (as they take longer to run).

Unit test projects are also likely to have different dependencies to integration or acceptance tests, therefore having separate projects per test type ensures that you're reducing the required project dependencies.

### Setup a New Unit Test Project as a Class Library

### Install the AutoFixture.Xunit and AutoFixture.AutoMoq NuGet Packages

    Note that the AutoFixture.Xunit NuGet package also installs xunit and xunit extensions a (recommended) test framework

    Note that the AutoFixture.AutoMoq package also installs Moq as a (recommended) isolation framework

