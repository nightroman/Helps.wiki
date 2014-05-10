These commands

```PowerShell
    . Helps.ps1
    New-Helps Get-Item
```

create the help script template:

```PowerShell
    # Get-Item command help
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
---
