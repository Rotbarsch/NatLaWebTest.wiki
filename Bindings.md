## Table of Contents
- [Namespace: NatLaWebTest.Bindings](#namespace-natlawebtestbindings)
  - [Class: BrowserBindings](#class-browserbindings)
  - [Class: BrowserDialogBindings](#class-browserdialogbindings)
  - [Class: DownloadAssertionsBindings](#class-downloadassertionsbindings)
  - [Class: DownloadBindings](#class-downloadbindings)
  - [Class: ElementInteractionBindings](#class-elementinteractionbindings)
  - [Class: ElementStateBindings](#class-elementstatebindings)
  - [Class: HtmlElementAssertionsBindings](#class-htmlelementassertionsbindings)
  - [Class: JavaScriptBindings](#class-javascriptbindings)
  - [Class: KeyboardBindings](#class-keyboardbindings)
  - [Class: PlaywrightConfigurationBindings](#class-playwrightconfigurationbindings)
  - [Class: ScrollBindings](#class-scrollbindings)

<a id="namespace-natlawebtestbindings"></a>
# Namespace: NatLaWebTest.Bindings

<a id="class-natlawebtestbindingsactionsbrowserbindings"></a>
## Class: NatLaWebTest.Bindings.Actions.BrowserBindings

Step bindings for navigating and interacting with the current browser page.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| CloseCurrentPage | When the browser closes the current page | When step: Closes the current page and switches to another open page. |
| NavigateToNextHistoryEntry | When the next history entry is navigated to | When step: Navigates the browser to the next entry in its history. |
| NavigateToPreviousHistoryEntry | When the previous history entry is navigated to | When step: Navigates the browser to the previous entry in its history. |
| NavigateToUrl | When the browser navigates to '(.\*)' | When step: Navigates the current page to the specified URL.<br>*url*: The URL to navigate to. |
| ReloadCurrentPage | When the browser reloads the current page | When step: Reloads the current page. |
| RevokePermissions | When all permissions are revoked | When step: Revokes all browser permissions. |
| SetLocation | When the location of the device is set to latitude '(.\*)' and longitude '(.\*)' | When step: Sets the emulated device geolocation.<br>*latitude*: The latitude in degrees.<br>*longitude*: The longitude in degrees. |
| SetPermissions | When the following permissions are granted for origin '(.\*)': | When step: Grants the listed browser permissions to the specified origin.<br>*origin*: The origin to which the permissions apply.<br>*permissions*: The data table containing permission names in a "Permission Name" column. |
| SetViewPort | When the viewport of the current page is set to a width of '(.\*)' pixels and height of '(.\*)' pixels | When step: Sets the current page viewport to the specified dimensions.<br>*width*: The viewport width in pixels.<br>*height*: The viewport height in pixels. |
| StoreCurrentTitle | When the title of the current page is stored in variable '(.\*)' | When step: Stores the title of the current page in the specified variable.<br>*variableName*: The name of the variable that receives the current page title. |
| StoreCurrentUrl | When the URL of the current page is stored in variable '(.\*)' | When step: Stores the URL of the current page in a variable.<br>*variableName*: The target variable name. |
| SwitchToFrame | When the context switches to iframe '(.\*)' | Identifies the iframe by the provided locator and sets it as the active frame of the current page.<br>            All following element locator operations will happen on this iframe.<br>*frameLocator*: |
| SwitchToMainFrame | When the context switches to the main frame | Ensures the currently focused iframe (if any) is un-focused and all following element locator<br>            operations happen on the main frame of the current page. |
| SwitchToPageByIndex | When the browser switches to page at index (.\*) | When step: Switches to the open page at the specified zero-based index.<br>*index*: The zero-based index of the page to select. |
| SwitchToPageByTitle | When the browser switches to page with title '(.\*)' | When step: Switches to the open page with the specified title.<br>*title*: The exact title of the page to select. |


<a id="class-natlawebtestbindingsactionsbrowserdialogbindings"></a>
## Class: NatLaWebTest.Bindings.Actions.BrowserDialogBindings

Step bindings for configuring accept or dismiss behavior for browser dialogs.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| AcceptAlertBrowserDialog | When an alert dialog appears, accept it | When step: Configures the next alert dialog to be accepted. |
| AcceptAlertBrowserDialogWithStoredMessage | When an alert dialog appears, store its message in variable '(.\*)' and accept it | When step: Stores the next alert dialog message and accepts the dialog.<br>*variableName*: The target scenario variable name. |
| AcceptBeforeUnloadBrowserDialog | When a beforeunload dialog appears, accept it | When step: Configures the next beforeunload dialog to be accepted. |
| AcceptBeforeUnloadBrowserDialogWithStoredMessage | When a beforeunload dialog appears, store its message in variable '(.\*)' and accept it | When step: Stores the next beforeunload dialog message and accepts the dialog.<br>*variableName*: The target scenario variable name. |
| AcceptConfirmBrowserDialog | When a confirm dialog appears, accept it | When step: Configures the next confirm dialog to be accepted. |
| AcceptConfirmBrowserDialogWithStoredMessage | When a confirm dialog appears, store its message in variable '(.\*)' and accept it | When step: Stores the next confirm dialog message and accepts the dialog.<br>*variableName*: The target scenario variable name. |
| AcceptPromptBrowserDialog | When a prompt dialog appears, accept it | When step: Configures the next prompt dialog to be accepted without text. |
| AcceptPromptBrowserDialogWithStoredMessage | When a prompt dialog appears, store its message in variable '(.\*)' and accept it | When step: Stores the next prompt dialog message and accepts the dialog.<br>*variableName*: The target scenario variable name. |
| AcceptPromptBrowserDialogWithStoredMessageAndText | When a prompt dialog appears, store its message in variable '(.\*)' and accept it with the following text: '(.\*)' | When step: Stores the next prompt dialog message and accepts it with the specified text.<br>*variableName*: The target scenario variable name.<br>*promptInput*: The text to submit to the prompt. |
| AcceptPromptBrowserDialogWithStoredMessageAndText | When a prompt dialog appears, store its message in variable '(.\*)' and accept it with the following text: | When step: Stores the next prompt dialog message and accepts it with the specified text.<br>*variableName*: The target scenario variable name.<br>*promptInput*: The text to submit to the prompt. |
| AcceptPromptBrowserDialogWithText | When a prompt dialog appears, accept it with the following text: '(.\*)' | When step: Accepts the next prompt dialog with the specified text.<br>*promptInput*: The text to submit to the prompt. |
| AcceptPromptBrowserDialogWithText | When a prompt dialog appears, accept it with the following text: | When step: Accepts the next prompt dialog with the specified text.<br>*promptInput*: The text to submit to the prompt. |
| DismissAlertBrowserDialog | When an alert dialog appears, dismiss it | When step: Configures the next alert dialog to be dismissed. |
| DismissAlertBrowserDialogWithStoredMessage | When an alert dialog appears, store its message in variable '(.\*)' and dismiss it | When step: Stores the next alert dialog message and dismisses the dialog.<br>*variableName*: The target scenario variable name. |
| DismissBeforeUnloadBrowserDialog | When a beforeunload dialog appears, dismiss it | When step: Configures the next beforeunload dialog to be dismissed. |
| DismissBeforeUnloadBrowserDialogWithStoredMessage | When a beforeunload dialog appears, store its message in variable '(.\*)' and dismiss it | When step: Stores the next beforeunload dialog message and dismisses the dialog.<br>*variableName*: The target scenario variable name. |
| DismissConfirmBrowserDialog | When a confirm dialog appears, dismiss it | When step: Configures the next confirm dialog to be dismissed. |
| DismissConfirmBrowserDialogWithStoredMessage | When a confirm dialog appears, store its message in variable '(.\*)' and dismiss it | When step: Stores the next confirm dialog message and dismisses the dialog.<br>*variableName*: The target scenario variable name. |
| DismissPromptBrowserDialog | When a prompt dialog appears, dismiss it | When step: Configures the next prompt dialog to be dismissed. |
| DismissPromptBrowserDialogWithStoredMessage | When a prompt dialog appears, store its message in variable '(.\*)' and dismiss it | When step: Stores the next prompt dialog message and dismisses the dialog.<br>*variableName*: The target scenario variable name. |


<a id="class-natlawebtestbindingsactionsdownloadbindings"></a>
## Class: NatLaWebTest.Bindings.Actions.DownloadBindings

Provides binding steps for canceling or saving browser downloads.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| CancelDownload | When the download of file '(.\*)' is canceled | When step: Cancels the download of the specified file name.<br>*fileName*: The file name of the download to cancel. |
| SaveDownload | When the download of file '(.\*)' is saved to '(.\*)' | When step: Waits for download of provided filename to finish and saves the file to the target path.<br>*fileName*: The file name of the download to save.<br>*targetPath*: The target path where the download should be saved. |


<a id="class-natlawebtestbindingsactionselementinteractionbindings"></a>
## Class: NatLaWebTest.Bindings.Actions.ElementInteractionBindings

Step bindings for interacting with HTML elements.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| ClearElement | When the element '(.\*)' is cleared | When step: Clears the value of the specified element.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| ClickElement | When the element '(.\*)' is '(.\*)' | When step: Clicks the specified element using an action written as optional modifier keys, an optional<br>                mouse button, and either CLICKED or DOUBLE CLICKED. Modifiers are ALT, SHIFT, and CTRL; the button is<br>                LEFT, MIDDLE, or RIGHT and defaults to LEFT when omitted. For example: ALT + SHIFT + RIGHT DOUBLE CLICKED.<br>                Syntax is case-insensitive.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*click*: The mouse button, modifiers, and click type to use. |
| ClickElement | When the element '(.\*)' is '(.\*)' and held for '(.\*)' miliseconds | When step: Clicks the specified element while holding the mouse button for the requested duration.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*click*: The mouse button, modifiers, and click type to use.<br>*milliseconds*: The click duration in milliseconds. |
| DragOnto | When the element '(.\*)' is dragged onto element '(.\*)' | When step: Drags an element onto another element.<br>*elementSelector*: The CSS or Playwright locator selector for the element to drag.<br>*targetElementSelector*: The CSS or Playwright locator selector for the drop target. |
| DragTo | When the element '(.\*)' is dragged to coordinates '(.\*)', '(.\*)' | When step: Drags an element to page coordinates.<br>*elementSelector*: The CSS or Playwright locator selector for the element to drag.<br>*posX*: The horizontal destination coordinate in pixels.<br>*posY*: The vertical destination coordinate in pixels. |
| EnterValue | When the value '(.\*)' is entered into the element '(.\*)' | When step: Enters the specified value into the specified element.<br>*value*: The value to enter.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| EnterValueMultiline | When the following value is entered into the element '(.\*)': | When step: Enters a multiline value into the specified element.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*value*: The multiline value to enter. |
| FocusElement | When the element '(.\*)' is focused | When step: Moves keyboard focus to the specified element.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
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
| StoreElementHeight | When the height of element '(.\*)' is stored in variable '(.\*)' | When step: Stores the rounded height of an element in a scenario variable.<br>*elementSelector*: The CSS or Playwright locator selector.<br>*variableName*: The target scenario variable name. |
| StoreElementPositionX | When the X Position of element '(.\*)' is stored in variable '(.\*)' | When step: Stores the rounded horizontal position of an element in a scenario variable.<br>*elementSelector*: The CSS or Playwright locator selector.<br>*variableName*: The target scenario variable name. |
| StoreElementPositionY | When the Y Position of element '(.\*)' is stored in variable '(.\*)' | When step: Stores the rounded vertical position of an element in a scenario variable.<br>*elementSelector*: The CSS or Playwright locator selector.<br>*variableName*: The target scenario variable name. |
| StoreElementWidth | When the width of element '(.\*)' is stored in variable '(.\*)' | When step: Stores the rounded width of an element in a scenario variable.<br>*elementSelector*: The CSS or Playwright locator selector.<br>*variableName*: The target scenario variable name. |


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


<a id="class-natlawebtestbindingsactionsscrollbindings"></a>
## Class: NatLaWebTest.Bindings.Actions.ScrollBindings

Step bindings for scrolling the current page and reading its dimensions and scroll offsets.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| ScrollBy | When the current page is scrolled by '(.\*)' pixels horizontally and '(.\*)' pixels vertically | When step: Scrolls the page by the specified horizontal and vertical distances.<br>*x*: The horizontal distance in pixels.<br>*y*: The vertical distance in pixels. |
| ScrollByHorizontal | When the current page is scrolled by '(.\*)' pixels horizontally | When step: Scrolls the current page horizontally by the specified distance.<br>*x*: The horizontal distance in pixels. |
| ScrollByVertical | When the current page is scrolled by '(.\*)' pixels vertically | When step: Scrolls the current page vertically by the specified distance.<br>*y*: The vertical distance in pixels. |
| ScrollToCoordinates | When the current page is scrolled to coordinates '(.\*)';'(.\*)' | When step: Scrolls the current page to the specified coordinates.<br>*x*: The horizontal scroll offset in pixels.<br>*y*: The vertical scroll offset in pixels. |
| StoreHorizontalScrollPosition | When the horizontal scroll position of the current page is stored in variable '(.\*)' | When step: Stores the current horizontal scroll offset in a scenario variable.<br>*variableName*: The target scenario variable name. |
| StorePageHeight | When the page height is stored in variable '(.\*)' | When step: Stores the current page viewport height in a scenario variable.<br>*variableName*: The target scenario variable name. |
| StorePageWidth | When the page width is stored in variable '(.\*)' | When step: Stores the current page viewport width in a scenario variable.<br>*variableName*: The target scenario variable name. |
| StoreVerticalScrollPosition | When the vertical scroll position of the current page is stored in variable '(.\*)' | When step: Stores the current vertical scroll offset in a scenario variable.<br>*variableName*: The target scenario variable name. |


<a id="class-natlawebtestbindingsassertionsdownloadassertionsbindings"></a>
## Class: NatLaWebTest.Bindings.Assertions.DownloadAssertionsBindings

Provides step definitions for assertions about initiated file downloads.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| AssertDownloadExists | Then download of file '(.\*)' started | Checks whether the current page has initiated a download with the specified file name.<br>*fileName*: The suggested file name of the download. |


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
| AssertElementHasClass | Then the element '(.\*)' has class '(.\*)' | Then step: Asserts that an element matching the specified selector has the specified class.<br>                An element can have multiple classes, and this assertion checks for the presence of the specified class among them.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*className*: The class name. |
| AssertElementHasInnerText | Then the element '(.\*)' has inner text '(.\*)' | Then step: Asserts that an element matching the specified selector has the specified inner text.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*innerText*: The expected inner text. |
| AssertElementHasInnerText | Then the element '(.\*)' has the following inner text: | Then step: Asserts that an element matching the specified selector has the specified inner text.<br>*elementSelector*: The CSS or Playwright locator selector for the element.<br>*innerText*: The expected inner text. |
| AssertElementIsChecked | Then the element '(.\*)' is checked | Then step: Asserts that an element matching the specified CSS or Playwright locator selector is checked.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| AssertElementIsEnabled | Then the element '(.\*)' is enabled | Then step: Asserts that an element matching the specified CSS or Playwright locator selector is enabled.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| AssertElementIsFocused | Then the element '(.\*)' is focused | Then step: Asserts that an element matching the specified selector is currently focused.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| AssertElementIsNotChecked | Then the element '(.\*)' is not checked | Then step: Asserts that an element matching the specified CSS or Playwright locator selector is not checked.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| AssertElementIsNotEnabled | Then the element '(.\*)' is not enabled | Then step: Asserts that an element matching the specified CSS or Playwright locator selector is not enabled.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| AssertElementIsNotFocused | Then the element '(.\*)' is not focused | Then step: Asserts that an element matching the specified selector is not currently focused.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| AssertElementIsNotVisible | Then the element '(.\*)' is not visible | Then step: Asserts that an element matching the specified CSS or Playwright locator selector is not visible.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |
| AssertElementIsVisible | Then the element '(.\*)' is visible | Then step: Asserts that an element matching the specified CSS or Playwright locator selector is visible.<br>*elementSelector*: The CSS or Playwright locator selector for the element. |


<a id="class-natlawebtestbindingssetupplaywrightconfigurationbindings"></a>
## Class: NatLaWebTest.Bindings.Setup.PlaywrightConfigurationBindings

Step bindings for preparing Playwright browser instances.

| MethodName | BindingValue | Comments |
|------------|--------------|----------|
| SetupBrowser | Given the browser is prepared | Given step: Initializes the browser used by the current scenario. |

