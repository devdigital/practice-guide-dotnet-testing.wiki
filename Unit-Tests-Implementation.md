### Postfix your Unit Test Project Names with .UnitTests

    You should postfix any unit test project name with .UnitTests

*Why?*

Using an explicit `.UnitTests` name at the end of your unit test Visual Studio projects/assemblies ensures that developers know the appropriate location for their quick running unit tests.

It also allows you to easily identify the unit test projects to execute during a commit build. If test projects contained a mixture of unit and integration tests, it would be harder to differentiate between them to determine which to run on commit builds, and which tests to only run during a nightly build (as they take longer to run).

Unit test projects are also likely to have different dependencies to integration or acceptance tests, therefore having separate projects per test type ensures that you're reducing the required project dependencies.

### Setup a New Unit Test Project as a Class Library

TODO

### Install the AutoFixture.Xunit and AutoFixture.AutoMoq NuGet Packages

The fastest way to get started with unit testing with a new unit test project is to install just two NuGet packages - `AutoFixture.Xunit` and `AutoFixture.AutoMoq`. Installing these two packages also installs all of the required and recommended test and isolation frameworks.

    Note that the AutoFixture.Xunit NuGet package also installs 
    xunit and xunit extensions as a (recommended) test framework

[xUnit.net](https://github.com/xunit/xunit) is the recommended test framework because of its extensibility and compatibility with AutoFixture.

    Note that the AutoFixture.AutoMoq package also installs 
    Moq as a (recommended) isolation framework

[Moq](https://github.com/Moq/moq4) is the recommended isolation framework because of its fluent interface and compatibility with AutoFixture.

### Put Your Tests in a Tests folder

TODO

### Use Fact for Tests with No Parameters

TODO

### Use Theory and InlineData for Simple Parameterised Tests

```csharp
[Theory]
[InlineData(4)]
[InlineData(5)]
public void Test(int i)
{
    Assert.Equal(4, i);
}
```

### Use Theory, AutoData for Tests with Parameters Created By AutoFixture

    Note that the AutoData attribute is in the Ploeh.AutoFixture.Xunit namespace

### Use Theory, AutoData for Tests with Mock Parameters

```csharp
[Theory, AutoData]
public void Test(Mock<IMyInterface> param)
{
   ...
}
```

TODO