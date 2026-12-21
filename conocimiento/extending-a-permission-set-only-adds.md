---
bc-version: [all]
domain: security
keywords: [permissionset, permissionsetextension, elevate, additive, ExcludedPermissionSets]
technologies: [al]
countries: [w1]
application-area: [all]
---

# Extending a permission set only adds permissions

## Description

Extending a permission set in AL is additive, so an extension can give elevated privileges to a set that was meant to be limited. Users who already have that set get the new permissions.

## Best Practice

Create a separate assignable permission set for the new objects and let an administrator assign it. When composing a set that must leave something out, use `ExcludedPermissionSets`.

## Anti Pattern

Adding write access to new tables through an extension of a read-only set because it is already assigned to everybody.

Source: [Permission set object](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/devenv-permissionset-object)
