## Table of Contents
- [Namespace: NatLaWebTest.Bindings](#namespace-natlawebtestbindings)
  - [Class: BrowserBindings](#class-browserbindings)
  - [Class: BrowserDialogAssertionsBindings](#class-browserdialogassertionsbindings)
  - [Class: BrowserDialogBindings](#class-browserdialogbindings)
  - [Class: ElementInteractionBindings](#class-elementinteractionbindings)
  - [Class: ElementStateBindings](#class-elementstatebindings)
  - [Class: HtmlElementAssertionsBindings](#class-htmlelementassertionsbindings)
  - [Class: JavaScriptBindings](#class-javascriptbindings)
  - [Class: KeyboardBindings](#class-keyboardbindings)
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
| SwitchToPageByIndex | When the browser switches to page at index (.\*) | When step: Switches to the open page at the specified zero-based index.<br>*index*: The zero-based index of the page to select. |
| SwitchToPageByTitle | When the browser switches to page with title '(.\*)' | When step: Switches to the open page with the specified title.<br>*title*: The exact title of the page to select. |


<a id="class-natlawebtestbindingsactionsbrowserdialogbindings"></a>
## Class: NatLaWebTest.Bindings.Actions.BrowserDialogBindings

Step bindings for accepting, dismissing, and inspecting browser dialogs.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| AcceptBrowserDialog | When the browser dialog is accepted | Accepts the currently open browser dialog. |
| AcceptBrowserDialogWithInput | When the browser dialog is accepted with input '(.\*)' | Accepts the currently open prompt dialog with the specified input.<br>*input*: The value to submit to the prompt. |
| DismissBrowserDialog | When the browser dialog is dismissed | Dismisses the currently open browser dialog. |
| StoreBrowserDialogMessage | When the message of the browser dialog is stored in variable '(.\*)' | Stores the currently open dialog's message in a scenario variable.<br>*variableName*: The target scenario variable name. |


<a id="class-natlawebtestbindingsactionselementinteractionbindings"></a>
## Class: NatLaWebTest.Bindings.Actions.ElementInteractionBindings

Step bindings for interacting with HTML elements.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| ClearElement | When the element '(.\*)' is cleared | When step: Clears the value of the specified element.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| ClickElement | When the element '(.\*)' is '(.\*)' | When step: Clicks the specified element using an action written as optional modifier keys, an optional<br>                mouse button, and either CLICKED or DOUBLE CLICKED. Modifiers are ALT, SHIFT, and CTRL; the button is<br>                LEFT, MIDDLE, or RIGHT and defaults to LEFT when omitted. For example: ALT + SHIFT + RIGHT DOUBLE CLICKED.<br>                Syntax is case-insensitive.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*click*: The mouse button, modifiers, and click type to use. |
| EnterValue | When the value '(.\*)' is entered into the element '(.\*)' | When step: Enters the specified value into the specified element.<br>*value*: The value to enter.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| EnterValueMultiline | When the following value is entered into the element '(.\*)': | When step: Enters a multiline value into the specified element.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*value*: The multiline value to enter. |
| HoverElement | When the element '(.\*)' is hovered on for '(.\*)' seconds | When step: Hovers over the specified element for the specified duration.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*seconds*: The number of seconds to keep the pointer over the element. |
| HoverElement | When the element '(.\*)' is hovered on | When step: Hovers over the specified element for one second.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| SelectFile | When the file '(.\*)' is selected in element '(.\*)' | When step: Selects the specified file in the specified file input element.<br>*fileName*: The file path to select.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| SelectFiles | When the following files are selected in element '(.\*)' | When step: Selects the files listed in the data table in the specified file input element.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*fileNames*: The data table containing file paths in a "File Name" column. |
| SelectItem | When the item '(.\*)' is selected in element '(.\*)' | When step: Selects the specified item in the specified select element.<br>*itemName*: The item value or label to select.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| SelectItems | When the following items are selected in element '(.\*)' | When step: Selects the specified item in the specified select element.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*items*: The data table containing item values or labels in an "Item Name" column. |
| SetElementCheckState | When the element '(.\*)' is (checked\\|unchecked\\|indeterminate) | When step: Sets the specified checkable element to checked, unchecked, or indeterminate.<br>*elementName*: The CSS or Playwright locator selector for the element.<br>*checkBoxState*: The checkbox state to apply. |


<a id="class-natlawebtestbindingsactionselementstatebindings"></a>
## Class: NatLaWebTest.Bindings.Actions.ElementStateBindings

Step bindings for retrieving HTML element state and storing it in scenario variables.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| GetAttributeValue | When the value of attribute '(.\*)' of element '(.\*)' is stored in variable '(.\*)' | When step: Stores an attribute value of the specified element in a scenario variable.<br>*attributeName*: The name of the attribute to read.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*variableName*: The target scenario variable name. |
| GetClassValue | When the classes of element '(.\*)' are stored in variable '(.\*)' | When step: Stores the class attribute of the specified element in a scenario variable.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*variableName*: The target scenario variable name. |
| GetCssValue | When the value of CSS rule '(.\*)' of element '(.\*)' is stored in variable '(.\*)' | When step: Stores the computed CSS value of the specified element in a scenario variable.<br>*cssRule*: The CSS property name to read.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*variableName*: The target scenario variable name. |
| GetInnerHtml | When the inner HTML of element '(.\*)' is stored in variable '(.\*)' | When step: Stores the inner HTML of the specified element in a scenario variable.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*variableName*: The target scenario variable name. |
| GetInnerText | When the inner text of element '(.\*)' is stored in variable '(.\*)' | When step: Stores the inner text of the specified element in a scenario variable.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*variableName*: The target scenario variable name. |
| GetInputValue | When the value of input element '(.\*)' is stored in variable '(.\*)' | When step: Stores the current input value of the specified element in a scenario variable.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*variableName*: The target scenario variable name. |


<a id="class-natlawebtestbindingsactionsjavascriptbindings"></a>
## Class: NatLaWebTest.Bindings.Actions.JavaScriptBindings

Step bindings for executing JavaScript in the current browser page.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| ExecuteJavaScript | When the following JavaScript is executed: | When step: Executes the specified JavaScript code in the context of the current page.<br>*script*: The JavaScript code to execute. |


<a id="class-natlawebtestbindingsactionskeyboardbindings"></a>
## Class: NatLaWebTest.Bindings.Actions.KeyboardBindings

Step bindings for typing text and pressing keys through the keyboard.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| SendKey | When the '(.\*)' key is pressed on the keyboard | When step: Presses the specified key or key combination through the keyboard.<br>*key*: The Playwright key name or key combination, such as Enter or Control+A. |
| SendKey | When the '(.\*)' keys are pressed on the keyboard | When step: Presses the specified key or key combination through the keyboard.<br>*key*: The Playwright key name or key combination, such as Enter or Control+A. |
| SendTypedKeyboardInput | When the '(.\*)' is typed via keyboard: | When step: Types the specified text or multiline text through the keyboard.<br>*input*: The text to type. |
| SendTypedKeyboardInput | When the following is typed via keyboard: | When step: Types the specified text or multiline text through the keyboard.<br>*input*: The text to type. |


<a id="class-natlawebtestbindingsassertionsbrowserdialogassertionsbindings"></a>
## Class: NatLaWebTest.Bindings.Assertions.BrowserDialogAssertionsBindings

Assertion bindings for browser dialog presence and type.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| AssertBrowserDialogOpened | Then a browser dialog opened | Asserts that a browser dialog opens, waiting briefly for the dialog event. |
| AssertBrowserDialogType | Then the browser dialog is of type '(.\*)' | Asserts the type of the currently open browser dialog.<br>*dialogType*: The expected dialog type. |
| AssertNoBrowserDialogOpened | Then no browser dialog opened | Asserts that no browser dialog is currently open. |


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

