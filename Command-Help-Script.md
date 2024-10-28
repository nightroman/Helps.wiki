Use these commands

```powershell
. Helps.ps1
New-Helps Get-Item
```

to create the help script template:

```powershell
### Get-Item
@{
    command = 'Get-Item'
    synopsis = ''
    description = ''
    sets = @{
        LiteralPath = ''
        Path = ''
    }
    parameters = @{
        Credential = ''
        Exclude = ''
        Filter = ''
        Force = ''
        Include = ''
        LiteralPath = ''
        Path = ''
        UseTransaction = ''
    }
    inputs = @(
        @{
            type = ''
            description = ''
        }
    )
    outputs = @(
        @{
            type = 'System.IO.FileInfo'
            description = ''
        }
        @{
            type = 'System.IO.DirectoryInfo'
            description = ''
        }
    )
    notes = ''
    examples = @(
        @{
            #title = ''
            #introduction = ''
            code = {
            }
            remarks = ''
            test = { . $args[0] }
        }
    )
    links = @(
        @{ text = ''; URI = '' }
    )
}
```

## `parameters`

The field `parameters` is a hashtable.

Keys are parameter names.

Values are strings or hashtables.
Strings are simple parameters descriptions.
Hashtables may describe more parameter details:

```powershell
    parameters = @{
        MyParameter = @{
            description = '...'
            default = '...'
            wildcard = $true
            required = $true
        }
    }
```
