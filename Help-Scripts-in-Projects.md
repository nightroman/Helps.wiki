## Helps (script, this project)

* [Helps.ps1-Help.ps1 - common skeleton for all cultures](https://github.com/nightroman/Helps/blob/master/Demo/Helps.ps1-Help.ps1)
    * [en-US/Helps.ps1-Help.psd1 - English content](https://github.com/nightroman/Helps/blob/master/Demo/en-US/Helps.ps1-Help.psd1)
    * [ru-RU/Helps.ps1-Help.psd1 - Russian content](https://github.com/nightroman/Helps/blob/master/Demo/ru-RU/Helps.ps1-Help.psd1)

Help is created for the script and its functions. This is the example of a
localized help script skeleton and several content scripts.

## Invoke-Build (script and functions)

[Invoke-Build.ps1-Help.ps1](https://github.com/nightroman/Invoke-Build/blob/master/Invoke-Build.ps1-Help.ps1)

* Help is created for the script and its functions.
* Help is in English only.

This help script uses pre-formatted text for all topics. This is arguably the
simplest way, in particular because it is literally WYSIWYG. But it requires an
editor that can format text 80 columns width (well, this can be done manually,
too...). Proper indentation should be used as well, for example, for the most
of topics it should be 4 columns but other topics like parameters should use 8.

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
