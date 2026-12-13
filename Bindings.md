## Table of Contents
- [Namespace: NatLaWebTest.Bindings](#namespace-natlawebtestbindings)
  - [Class: BrowserBindings](#class-browserbindings)
  - [Class: ElementInteractionBindings](#class-elementinteractionbindings)
  - [Class: HtmlElementAssertionsBindings](#class-htmlelementassertionsbindings)
  - [Class: PlaywrightConfigurationBindings](#class-playwrightconfigurationbindings)

<a id="namespace-natlawebtestbindings"></a>
# Namespace: NatLaWebTest.Bindings

<a id="class-natlawebtestbindingsactionsbrowserbindings"></a>
## Class: NatLaWebTest.Bindings.Actions.BrowserBindings

Step bindings for navigating and interacting with the current browser page.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| NavigateToUrl | When the browser navigates to '(.\*)' | When step: Navigates the current page to the specified URL.<br>*url*: The URL to navigate to. |
| StoreCurrentTitle | When the title of the current page is stored in variable '(.\*)' | When step: Stores the title of the current page in the specified variable.<br>*variableName*: The name of the variable that receives the current page title. |
| StoreCurrentUrl | When the URL of the current page is stored in variable '(.\*)' | When step: Stores the URL of the current page in a variable.<br>*variableName*: The target variable name. |


<a id="class-natlawebtestbindingsactionselementinteractionbindings"></a>
## Class: NatLaWebTest.Bindings.Actions.ElementInteractionBindings

Step bindings for interacting with HTML elements.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| ClickElement | When the element '(.\*)' is '(.\*)' | When step: Clicks the specified element using an action written as optional modifier keys, an optional<br>                mouse button, and either CLICKED or DOUBLE CLICKED. Modifiers are ALT, SHIFT, and CTRL; the button is<br>                LEFT, MIDDLE, or RIGHT and defaults to LEFT when omitted. For example: ALT + SHIFT + RIGHT DOUBLE CLICKED.<br>                Syntax is case-insensitive.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*click*: The mouse button, modifiers, and click type to use. |


<a id="class-natlawebtestbindingsassertionshtmlelementassertionsbindings"></a>
## Class: NatLaWebTest.Bindings.Assertions.HtmlElementAssertionsBindings

Step bindings for asserting the presence and state of HTML elements on the current page.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| AssertElementDoesNotExist | Then the element '(.\*)' does not exist | Then step: Asserts that no element matching the specified CSS or Playwright locator selector exists.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| AssertElementDoesNotHaveAttribute | Then the element '(.\*)' does not have attribute '(.\*)' | Then step: Asserts that an element matching the specified selector does not have the specified attribute.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*attribute*: The attribute name. |
| AssertElementDoesNotHaveClass | Then the element '(.\*)' does not have class '(.\*)' | Then step: Asserts that an element matching the specified selector does not have the specified class.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*className*: The class name. |
| AssertElementDoesNotHaveInnerText | Then the element '(.\*)' does not have inner text '(.\*)' | Then step: Asserts that an element matching the specified selector does not have the specified inner text.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*innerText*: The inner text that must not match. |
| AssertElementDoesNotHaveInnerText | Then the element '(.\*)' does not have the following inner text: | Then step: Asserts that an element matching the specified selector does not have the specified inner text.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*innerText*: The inner text that must not match. |
| AssertElementExists | Then the element '(.\*)' exists | Then step: Asserts that at least one element matching the specified CSS or Playwright locator selector exists.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| AssertElementHasAttribute | Then the element '(.\*)' has attribute '(.\*)' | Then step: Asserts that an element matching the specified selector has the specified attribute.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*attribute*: The attribute name. |
| AssertElementHasClass | Then the element '(.\*)' has class '(.\*)' | Then step: Asserts that an element matching the specified selector has the specified class.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*className*: The class name. |
| AssertElementHasInnerText | Then the element '(.\*)' has inner text '(.\*)' | Then step: Asserts that an element matching the specified selector has the specified inner text.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*innerText*: The expected inner text. |
| AssertElementHasInnerText | Then the element '(.\*)' has the following inner text: | Then step: Asserts that an element matching the specified selector has the specified inner text.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*innerText*: The expected inner text. |
| AssertElementIsChecked | Then the element '(.\*)' is checked | Then step: Asserts that an element matching the specified CSS or Playwright locator selector is checked.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| AssertElementIsEnabled | Then the element '(.\*)' is enabled | Then step: Asserts that an element matching the specified CSS or Playwright locator selector is enabled.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| AssertElementIsNotChecked | Then the element '(.\*)' is not checked | Then step: Asserts that an element matching the specified CSS or Playwright locator selector is not checked.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| AssertElementIsNotEnabled | Then the element '(.\*)' is not enabled | Then step: Asserts that an element matching the specified CSS or Playwright locator selector is not enabled.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| AssertElementIsNotVisible | Then the element '(.\*)' is not visible | Then step: Asserts that an element matching the specified CSS or Playwright locator selector is not visible.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| AssertElementIsVisible | Then the element '(.\*)' is visible | Then step: Asserts that an element matching the specified CSS or Playwright locator selector is visible.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |


<a id="class-natlawebtestbindingssetupplaywrightconfigurationbindings"></a>
## Class: NatLaWebTest.Bindings.Setup.PlaywrightConfigurationBindings

Step bindings for preparing Playwright browser instances.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| SetupBrowser | Given the browser is prepared | Given step: Initializes the browser used by the current scenario. |

