
## Helps module - PowerShell help builder

The module builds PowerShell MAML help files from PowerShell help scripts.
Help scripts are almost WYSIWYG, they look very similar to the result help.
Still, they are just scripts and this makes a lot of useful features easy.
One of them is building help files for several cultures.

## Quick Start

**Step 1:** Download and unzip Helps to one of the PowerShell module
directories. See `$env:PSModulePath`:

    PS> $env:PSModulePath
    C:\Users\...\Documents\WindowsPowerShell\Modules;...

**Step 2:** Choose the command, for example *My-Command* cmdlet from *MyModule*,
and make the command available, that is load the module (or dot-source scripts
for functions):

    Import-Module MyModule

**Step 3:** Import the Helps module:

    Import-Module Helps

**Step 4:** Create and save the template help script of *My-Command*, open the
script in an editor and modify it (at least the synopsis should not be empty):

    New-Helps -Command My-Command > MyModule.dll-Help.ps1

**Step 5:** Build the PowerShell help *Module.dll-Help.xml* from
*MyModule.dll-Help.ps1* and ensure the result is in the module directory:

    Convert-Helps MyModule.dll-Help.ps1 MyModule.dll-Help.xml

That is it. In a new PowerShell session import the module and get the command
help:

    Import MyModule
    Get-Help My-Command

## Command Help Script

    New-Helps -Command Get-Item

This command creates the help script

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
            @{
                text = ''
                URI = ''
            }
        )
    }

## Provider Help Script

    New-Helps -Provider FileSystem

This command creates the help script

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
            @{
                text = ''
                URI = ''
            }
        )
    }

## Localized Help Script

    New-Helps -Provider FileSystem -LocalizedData data

This command creates the template hashtable to be used in several localized
*.psd1* files and the help script with references to the localized data

    # FileSystem provider data
    $data = @{
        FileSystemSynopsis = ''
        FileSystemDescription = ''
        FileSystemTasksTitle1 = ''
        FileSystemTasksDescription1 = ''
        FileSystemTasksExamplesIntroduction1 = ''
        FileSystemTasksExamplesRemarks1 = ''
        FileSystemParametersDescription1 = ''
        FileSystemParametersValuesDescription1 = ''
    }

    # FileSystem provider help
    @{
        provider = 'FileSystem'
        drives = ''
        synopsis = $data.FileSystemSynopsis
        description = $data.FileSystemDescription
        capabilities = 'Filter, ShouldProcess'
        tasks = @(
            @{
                title = $data.FileSystemTasksTitle1
                description = $data.FileSystemTasksDescription1
                examples = @(
                    @{
                        #title = ''
                        introduction = $data.FileSystemTasksExamplesIntroduction1
                        code = {
                        }
                        remarks = $data.FileSystemTasksExamplesRemarks1
                        test = { . $args[0] }
                    }
                )
            }
        )
        parameters = @(
            @{
                name = ''
                type = ''
                description = $data.FileSystemParametersDescription1
                cmdlets = ''
                values = @(
                    @{
                        value = ''
                        description = $data.FileSystemParametersValuesDescription1
                    }
                )
            }
        )
        links = @(
            @{
                text = ''
                URI = ''
            }
        )
    }
