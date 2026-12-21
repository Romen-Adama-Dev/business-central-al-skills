---
bc-version: [all]
domain: style
keywords: [analyzer, codecop, path, bin, pipeline]
technologies: [al]
countries: [w1]
application-area: [all]
---

# Load the AL analyzers from bin in custom tooling since 2026 release wave 2

## Description

Starting with Business Central 2026 release wave 2, the AL Language extension places its analyzer assemblies in the `bin` folder. They used to be in `bin/Analyzers`. Names such as `${CodeCop}` in `al.codeAnalyzers` are not affected.

## Best Practice

In scripts that load the assemblies by path, use `bin`. If the same script has to serve older versions of the extension, look in both folders and fail when neither has the analyzer.

## Anti Pattern

Changing `${CodeCop}` in the VS Code settings to an explicit path, or letting a pipeline continue without analyzers because the old folder is missing.

Source: [The code analysis tool](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-using-code-analysis-tool)
