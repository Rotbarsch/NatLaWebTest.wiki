# TestReport

NatLaWebTest can generate HTML reports from Reqnroll feature and scenario runs. The report hooks collect feature, scenario, and step details, then write the configured report file(s) after the test run finishes.

## Configuration

Add a `testReport` object to `rotbarsch.reqnroll.json` (or an environment-specific settings file loaded by Reqnroll):

```json
{
  "browserType": "Chromium",
  "browserMode": "LaunchBundled",
  "testReport": {
	"enabled": true,
	"reportScope": "TestRun",
	"directoryTemplate": "TestResults/{{formatDate TestRun.StartTime 'yyyyMMdd'}}",
	"fileNameTemplate": "{{formatDate TestRun.StartTime 'yyyyMMdd-HHmmss'}}.html",
	"reportTemplate": null,
	"screenshotSettings": {
	  "enableScreenshots": true,
	  "screenshotFormat": "Jpeg",
	  "screenshotQuality": 80
	}
  }
}
```

All settings are optional. Defaults are enabled reporting, `TestRun` scope, the embedded HTML template, screenshots enabled, JPEG screenshots, and quality 80. The default output directory is `TestResults_<scope start date>` and the default name is `<scope>_<scope start timestamp>.html`. The output directory is relative to the test process's working directory unless an absolute path is used.

| Setting | Purpose |
| --- | --- |
| `enabled` | Enables or disables the report hooks and screenshot collection. |
| `reportScope` | Selects `TestRun`, `Feature`, or `Scenario` output. |
| `directoryTemplate` | Handlebars template for the output directory. If omitted, uses the scope's start date. |
| `fileNameTemplate` | Handlebars template for the output file name. If omitted, uses the scope's start timestamp and avoids overwriting existing files by appending `_1`, `_2`, etc. |
| `reportTemplate` | Path to a custom Handlebars HTML template. If omitted or empty, uses the embedded template for the selected scope. |
| `screenshotSettings.enableScreenshots` | Captures a screenshot after each step when enabled. When disabled, reports contain an empty screenshot placeholder. |
| `screenshotSettings.screenshotFormat` | Screenshot format: `Png`, `Jpeg`, or `WebP`. |
| `screenshotSettings.screenshotQuality` | Screenshot quality passed to Playwright (default `80`). |

A supplied `fileNameTemplate` opts into that exact path and can overwrite an existing report. Use the default naming behavior if each run must preserve earlier files. Directory and filename templates are Handlebars expressions and can use the `formatDate` helper, which accepts `DateTime` or `DateTimeOffset` values and a .NET date/time format string.

## Report scope and template context

The scope determines both how many files are generated and the top-level object available to the HTML template:

| `reportScope` | Output | Template context |
| --- | --- | --- |
| `TestRun` | One file for the complete run | `TestRun` |
| `Feature` | One file per feature | `Feature` |
| `Scenario` | One file per scenario | `Scenario` |

For example, the default test-run template iterates over `TestRun.Features`, then each feature's `Scenarios` and each scenario's `Steps`. Feature- and scenario-scope templates receive only that individual feature or scenario as their root context. A custom `reportTemplate` is applied to every output generated for the selected scope; use the corresponding root object in its Handlebars expressions.

The report models expose titles, descriptions, tags, start and finish times, scenario arguments, step text and status, screenshots, and recorded exceptions. The embedded templates present these details in HTML, including error messages and stack traces where present.

## Lifecycle

Reqnroll bindings start collecting data before the test run, feature, and scenario; after each step they collect the step status, error, and browser screenshot. At scenario and feature completion, their errors and finish times are recorded. At test-run completion, the selected report scope is rendered and its file or files are written.

When `enabled` is false, the report driver skips collection and output. Exceptions raised while finishing the report are caught by the final Reqnroll hook and written to the test output log; report-generation errors are therefore logged there rather than rethrown from that hook.

## Custom templates

Set `reportTemplate` to a file path accessible from the test process. Templates use [Handlebars](https://handlebarsjs.com/) syntax. Select fields from the scope's root object, for example:

```handlebars
<h1>{{Feature.Title}}</h1>
{{#each Feature.Scenarios}}
  <h2>{{Title}}</h2>
  {{#each Steps}}
	<p>{{Status}}: {{StepText}}</p>
  {{/each}}
{{/each}}
```

The scope controls the required root name (`TestRun`, `Feature`, or `Scenario`). The report template is read from disk when the run is finished. Ensure the configured output directory exists or is writable by the test process; the service creates the directory when needed.
