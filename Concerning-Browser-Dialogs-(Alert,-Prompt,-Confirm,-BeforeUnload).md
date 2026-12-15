# Browser dialog bindings

These Reqnroll steps configure how the current Playwright page handles JavaScript browser dialogs. They cover `alert`, `confirm`, `prompt`, and `beforeunload` dialogs.

Configure the handler **before** the action that opens the dialog. A browser dialog blocks page interaction until it is handled, so a step placed after the triggering action is too late to configure that dialog.

## Accepting and dismissing dialogs

Use one of these `When` steps to choose the action for a dialog type:

| Dialog type | Accept | Dismiss |
| --- | --- | --- |
| Alert | `When an alert dialog appears, accept it` | `When an alert dialog appears, dismiss it` |
| Confirm | `When a confirm dialog appears, accept it` | `When a confirm dialog appears, dismiss it` |
| Prompt | `When a prompt dialog appears, accept it` | `When a prompt dialog appears, dismiss it` |
| Before-unload | `When a beforeunload dialog appears, accept it` | `When a beforeunload dialog appears, dismiss it` |

Accepting a prompt without supplying text passes no explicit text to Playwright (`null`); the browser uses the prompt's default value. Dismissing a prompt cancels it.

To accept a prompt with specific text, use either a quoted value or a Reqnroll doc string:

```gherkin
When a prompt dialog appears, accept it with the following text: 'Approved'
```

```gherkin
When a prompt dialog appears, accept it with the following text:
	"""
	Approved from a doc string
	"""
```

There is no corresponding text-input step for dismissing a prompt.

## Storing the dialog message

Each dialog type can also store the dialog's message in a scenario variable while accepting or dismissing it. Replace `<type>` with `alert`, `confirm`, `prompt`, or `beforeunload` and choose `accept` or `dismiss`:

```gherkin
When a <type> dialog appears, store its message in variable 'dialogMessage' and accept it
When a <type> dialog appears, store its message in variable 'dialogMessage' and dismiss it
```

For example:

```gherkin
When a confirm dialog appears, store its message in variable 'confirmMessage' and accept it
And the element '#confirmButton' is 'LEFT CLICKED'
Then the value of variable 'confirmMessage' equals 'Are you sure?'
```

The variable is assigned after the dialog is handled and the dialog type is checked. The stored value is the dialog's message, not the result of accepting or dismissing it. For `beforeunload`, Playwright exposes an empty message, so the stored value is empty.

To both store a prompt's message and supply accepted text, use:

```gherkin
When a prompt dialog appears, store its message in variable 'promptMessage' and accept it with the following text: 'My response'
```

## No binding and default behavior

If no dialog-handling step has configured the current page, this framework's page wrapper handles dialogs automatically:

- `beforeunload` dialogs are accepted.
- `alert`, `confirm`, and `prompt` dialogs are dismissed.

This default does not store a message or assert which dialog type appeared. It is the wrapper's configured behavior, rather than a test assertion about the dialog.

## Multiple configuration steps and repeated dialogs

A configuration step replaces the current page's dialog callback; handlers do not accumulate or form a queue. **The most recently executed dialog-binding step wins.** For example:

```gherkin
When an alert dialog appears, accept it
And an alert dialog appears, dismiss it
And the element '#alertButton' is 'LEFT CLICKED'
```

The alert is dismissed because the second step replaced the first handler before the click.

The chosen handler is not consumed after one dialog. It remains active for subsequent dialogs on that page until another dialog-binding step replaces it (or the page is replaced). Therefore, a handler configured for an alert will also receive later dialogs; it does not fall back to the default behavior. Configure a new handler before each later dialog when its handling should differ.

The configured action is performed before the handler checks that the actual dialog type matches the configured type. A mismatch therefore still accepts or dismisses the dialog, then fails the scenario with an assertion. Message storage occurs only after that type check succeeds.

## Example

```gherkin
Scenario: Confirm and answer a prompt
	Given the browser is prepared
	When the browser navigates to '$(testPage)'
	And a confirm dialog appears, store its message in variable 'confirmMessage' and accept it
	And the element '#confirmDialogButton' is 'LEFT CLICKED'
	Then the value of variable 'confirmMessage' equals 'Test confirm message'
	When a prompt dialog appears, store its message in variable 'promptMessage' and accept it with the following text: 'Test response'
	And the element '#promptDialogButton' is 'LEFT CLICKED'
```

See `NatLaWebTest.Demo/Features/BrowserDialogs.feature` for executable examples of each dialog type and supported handling mode.
