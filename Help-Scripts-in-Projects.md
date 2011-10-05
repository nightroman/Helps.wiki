## Helps (script, this project)

[Helps.ps1-Help.ps1](https://github.com/nightroman/Helps/blob/master/Demo/Helps.ps1-Help.ps1)

* Help is created for the script and its functions.
* This is the example of a localized help script.

## Invoke-Build (script and functions)

[Invoke-Build.ps1-Help.ps1](https://github.com/nightroman/Invoke-Build/blob/master/Invoke-Build.ps1-Help.ps1)

* Help is created for the script and its functions.
* Help is in English only.

## Mdbc (binary module)

[Mdbc.dll-Help.ps1](https://github.com/nightroman/Mdbc/blob/master/en-US/Mdbc.dll-Help.ps1)

* Help is created for module cmdlets.
* The script contains test blocks that test help examples (it is done by `Test-Helps`).

## FarNet.PowerShellFar (cmdlets registered manually)

[PowerShellFar.dll-Help.ps1](http://code.google.com/p/farnet/source/browse/trunk/PowerShellFar/Commands/PowerShellFar.dll-Help.ps1)

* Help is created for cmdlets added to a runspace on creation.
* The script uses `Merge-Helps` for deriving help of child cmdlets from parent cmdlets.

## FarNet.PowerShellFar.FarMacro (binary module including provider)

[FarMacro.dll-Help.ps1](http://code.google.com/p/farnet/source/browse/trunk/PowerShellFar/Modules/FarMacro/FarMacro.dll-Help.ps1)

* Help is created for module cmdlets and a provider.
