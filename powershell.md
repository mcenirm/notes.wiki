# folder containing current script file

```powershell
$PSScriptRoot
```

* https://stackoverflow.com/a/5466355


# PS Gallery modules on disconnected system

1. download _OfflinePowerShellGetDeploy_ and required packages to external drive

   ```powershell
   #Requires -RunAsAdministrator
   $opsgd = 'OfflinePowerShellGetDeploy'
   $opsg = 'OfflinePowerShellGet'
   $offline = 'X:\offline'
   $repo = '\\localhost\X$\offline\repo'
   md $offline,$offline\repo
   Save-Module -Name $opsgd -Path $offline -Repository PSGallery
   Import-Module $offline\$opsgd
   Save-PowerShellGetForOffline -LocalFolder $offline\$opsg
   Save-Package -Name PSDscResources,Carbon -Provider NuGet -Source https://www.powershellgallery.com/api/v2 -Path $repo
   ```

2. move external drive to disconnected system

3. install _PowerShellGet_ on disconnected system

   ```powershell
   #Requires -RunAsAdministrator
   $opsg = 'OfflinePowerShellGet'
   $offline = 'X:\offline'
   $repo = '\\localhost\X$\offline\repo'
   Install-PowerShellGetOffline -LocalFolder $offline\$opsg
   Install-Package -Name PSDscResources,Carbon -Source $repo
   ```

* [Installing PowerShellGet on a disconnected system](https://docs.microsoft.com/en-us/powershell/scripting/gallery/how-to/working-with-local-psrepositories?view=powershell-7.1#installing-powershellget-on-a-disconnected-system)
