# Powershell

## 01 - Introduction to PowerShell

`Get-Help`
`Get-Help -Category HelpFile`   
`Get-Help COMMAND -ShowWindow`
`Get-Help COMMAND -Online`  
`Get-Help COMMAND -Examples`
`Get-Help COMMAND -Detailed` or `Get-Help COMMAND -Full`
`Get-Help COMMAND -Parameter <ParameterName>`

`Get-Command COMMAND | Select-Object HelpUri`   
`Get-Command COMMAND -Syntax`
`Get-Command Get-*FIREWALL*` -> _example looking for commands_

`Set-PSReadLineOption -PredictionSource HistoryAndPlugin`

`Save-Help` or `Update-Help`

`Get-Verb` -> _List all the available verbs_

`Get-Alias` -> _List all the available alias_
`New-Alias grep -Value Select-String`
`Remove-Alias grep`

Profile  
 `pwsh -NoProfile` loads powershell with no profile, otherwise will try to load profile file from one of these four `$PROFILE | Select-Object *` :
- _AllUsersAllHosts_: C:\Program Files\PowerShell\7\profile.ps1
- _AllUsersCurrentHost_: C:\Program Files\PowerShell\7\Microsoft.PowerShell_profile.ps1
- _CurrentUserAllHosts_: C:\Users\USER\Documents\PowerShell\profile.ps1
- _CurrentUserCurrentHost_: C:\Users\USER\Documents\PowerShell\Microsoft.PowerShell_profile.ps1

## 02 - Modules

`Get-Module` -> list only the imported modules
`Get-Module -ListAvailable` -> list all the modules

`Import-Module -Name MODULE`
`Import-Module -Name $PSHome\Route\to\modules\folder`

`Import-Module MODULE -UseWindowsPowerShell` -> initialize a command in compatibility mode with WindowsPowerShell
`Get-PSSession -Name WinPSCompatSession` -> see the compatilibility session list.

`Get-Command -Module MODULE` -> list all commands, functions and alias for that module.

`Remove-Module MODULE`