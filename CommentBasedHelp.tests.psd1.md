# Summary
This file allows the `CommentBasedHelp.tests.ps1 .PARAMETER` consistency tests handle necessary deltas in the help text for specific parameters.


# `ParameterDescriptionRewriteRules`

This hashkey's value is itself a `[hashtable]`, using parameter names for the internal hashtable's key and `[PSCustomObject]` arrays for each hashkey's value.

Not all parameters need to be present as hashkeys. Only add those hashkeys that require rewriting.

## Example
```PowerShell
Path = @(
    [PSCustomObject]@{
        Search = '.*'
        Replace = ''
    }
)
```
This nulls out the help text for -Path in all functions. This will always pass Pester. Use this when a parameter name is  used in multiple ways so no single consistent text can be found.

## Example
```PowerShell
PropertyName = @(

    # squash everything after the verb
    [PSCustomObject]@{
        Search  = '(remove|return|update).*'
        Replace = '(remove|return|update)'
    }

    # 'value' and 'key/value pair' are equivalent for -PropertyName in this example
    [PSCustomObject]@{
        Search  = '(value|key/value pair)'
        Replace = '(value|key/value pair)'
    }
)
```
`-ParmeterName` help text can vary after the verbs remove, return, or update. The trailing `.*` characters match everything, but return nothing.

'Value' and 'key/value pair' are used interchangeably, so the second pattern rewrites them to the same string.

## Example
```PowerShell
SectionName = @(
    # normalize 'name' and 'name(s)'
    [PSCustomObject]@{
        Search  = '\(s\)'
        Replace = ''
    }
)
```
Some functions specify a singular value for `-SectionName`, while others might take a `[string[]]`. To reflect that, the help text might specify "name" and "name(s)." This pattern rewrites to mask out the '(s)' bit of syntactic sugar.

# `ExcludeParameterDescriptionConsistencyCheck`

This hashkey's value is itself a `[hashtable]`, using parameter names for the internal hashtable's key and `[string[]]` arrays for each hashkey's value. Each name in the array corresponds to one function for which the parameter name is excluded from consistency checking

## Example
```PowerShell
SectionName = @(
    'Add-IniSection'
)
```
In this case, when help text for the parameter `-SectionName` across all functions is tested for consistency, function `Add-IniSection`'s help text for `-SectionName` will not be considered.

