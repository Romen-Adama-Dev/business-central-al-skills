---
bc-version: [all]
domain: testing
keywords: [test, sandbox, online, container, duration]
technologies: [al]
countries: [w1]
application-area: [all]
---

# Size test runs for where they execute

## Description

In an online sandbox, tests that take more than 15 minutes per method, or a large number of tests, are not allowed, and running tests more than one or two hours a day is not recommended.

## Best Practice

Keep each test codeunit under 2 minutes and 100 methods. Run full suites and CI in containers, and leave the online sandbox for a few manual checks.

## Anti Pattern

Pointing a nightly pipeline with the full suite at an online sandbox.

Source: [Testing the application](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-testing-application)
