# Introduction

[SpecFlow](https://specflow.org/) is [Cucumber](https://cucumber.io/) for [dotNet](https://dotnet.microsoft.com/).

## Cucumber
> Cucumber is a software tool used by computer programmers that supports behavior-driven development (BDD). Central to the Cucumber BDD approach is its plain language parser called Gherkin. It allows expected software behaviors to be specified in a logical language that customers can understand. As such, Cucumber allows the execution of feature documentation written in business-facing text.  It is often used for testing other software. It runs automated acceptance tests written in a behavior-driven development (BDD) style.
https://en.wikipedia.org/wiki/Cucumber_(software)

### Gherkin
> Gherkin is the language that Cucumber uses to define test cases. It is designed to be non-technical and human readable, and collectively describes use cases relating to a software system. The purpose behind Gherkin's syntax is to promote behavior-driven development practices across an entire development team, including business analysts and managers. It seeks to enforce firm, unambiguous requirements starting in the initial phases of requirements definition by business management and in other stages of the development lifecycle.
In addition to providing a script for automated testing, Gherkin's natural language syntax is designed to provide simple documentation of the code under test. Gherkin currently supports keywords in dozens of languages.
https://en.wikipedia.org/wiki/Cucumber_(software)#Gherkin_language

#### Writing Better Gherkin
[Writing Better Gherkin](https://cucumber.io/docs/bdd/better-gherkin/) is accomplished by writing [Scenarios](https://en.wikipedia.org/wiki/Cucumber_(software)#Scenarios) that describe the behaviour of the funcation under test rather than procedural step-by-step [[Test Methods]](https://docs.microsoft.com/en-us/dotnet/api/microsoft.visualstudio.testtools.unittesting.testmethodattribute?view=mstest-net-1.2.0) traditionally seen in Unit Tests. This allows stakeholders, designers, developers, testers, and consumers (i.e. everyone involved in the software development life cycle) to understand the product and contribute to [Quality by Design](https://en.wikipedia.org/wiki/Quality_by_Design).

## Migrating from Unit Test Writing to Gherkin

First, consider the following PageObject:
```csharp
public class LoginPage : BasePage
{
    #region Properties

    public static string RelativePath = "/login";
    public WebElement PasswordResetLink => new WebElement(By.Id("passwordReset"));
    public WebElement EmailAddressField => new WebElement(By.Id("emailAddress"));
    public WebElement SendResetEmailLink => new WebElement(By.Id("sendReset"));
    public WebElement MessageToaster => new WebElement(By.Id("messageToaster"));

    #endregion

    #region Methods

    public static void Open()
    {
        WebDriver.GoToUrl(BaseUrl + RelativePath);
    }

    public static void ResetPassword(string emailAddress)
    {
        PasswordResetLink.click();
        EmailAddressField.sendKeys(emailAddress);
        SendResetEmailLink.click();
    }

    #endregion
}
````

A well written Unit Test might look like:

```csharp
[TestClass]
public class AuthenticationTests : BaseTest
{
    [DataTestMethod]
    [DataRow("foo@example.com")]
    [DataRow("bar@example.com")]
    [TestCategory("Positive")]
    public void PasswordResetEmail(string username)
    {
        // Arrange
        string emailAddress = username = "@example.com";
        new LoginPage().Open();
        // Act
        new LoginPage().ResetPassword(emailAddress);
        // Assert
        Assert.AreEqual("Password Reset Email Sent!", new LoginPage().MessageToaster.Text);
    }
}
```

While a well written Gherkin document might look like:

```gherkin
Feature: Authentication
    As an end-user on the Login page,
    I should have the following options;
    Login, Signup, Reset Password.

@Positive
Scenario Outline: Password Reset Email
    Given I am '<user>' on the Login page
    When I request my password is reset
    Then I should see a message indicating my request was processed

    Examples:
    | user |
    | foo  |
    | bar  |
```

Clear text requirements, called [Steps](https://en.wikipedia.org/wiki/Cucumber_(software)#Steps)(Given, When, Then), are "bound" to a [Step Definition](https://en.wikipedia.org/wiki/Cucumber_(software)#Step_Definitions) using RegEx.

```csharp
[Binding]
public class AuthenticationSteps : BaseStep
{
    private string _emailAddress;
    
    [Given(@"I am '(.*)' on the Login page")]
    public void IAmOnTheLoginPage(string username)
    {
        // Arrange
        emailAddress = username = "@example.com";
        new LoginPage.Open();
    }
    
    [When(@"I request my password is reset")]
    public void  IRequestMyPasswordIsReset()
    {
        // Act
        new LoginPage().ResetPassword(emailAddress);
    }

    [Then(@"I should see a message indicating my request was processed")]
    public void ISeeMessageIndicatingRequestProcessed()
    {
        // Assert
        Assert.AreEqual("Password Reset Email Sent!", new LoginPage().MessageToaster.Text);
    }
}
```