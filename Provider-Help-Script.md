These commands

```PowerShell
    . Helps.ps1
    New-Helps -Provider FileSystem
```

create the help script template:

```PowerShell
    # FileSystem provider help
    @{
        provider = 'FileSystem'
        drives = ''
        synopsis = ''
        description = ''
        capabilities = 'Filter, ShouldProcess'
        tasks = @(
            @{
                title = ''
                description = ''
                examples = @(
                    @{
                        #title = ''
                        introduction = ''
                        code = {
                        }
                        remarks = ''
                        test = { . $args[0] }
                    }
                )
            }
        )
        parameters = @(
            @{
                name = ''
                type = ''
                description = ''
                cmdlets = ''
                values = @(
                    @{
                        value = ''
                        description = ''
                    }
                )
            }
        )
        links = @(
            @{ text = ''; URI = '' }
        )
    }
```
---
