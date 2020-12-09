# folder containing current script file

```powershell
$PSScriptRoot
```

* https://stackoverflow.com/a/5466355


# PS Gallery modules on disconnected system

1. download _OfflinePowerShellGetDeploy_ to external drive

   ```powershell
   #Requires -RunAsAdministrator
   $opsgd = 'OfflinePowerShellGetDeploy'
   $opsg = 'OfflinePowerShellGet'
   $offline = 'X:\offline'
   md $offline
   Save-Module -Name $opsgd -Path $offline -Repository PSGallery
   Import-Module $offline\$opsgd
   Save-PowerShellGetForOffline -LocalFolder $offline\$opsg
   ```

2. move external drive to disconnected system

3. install _PowerShellGet_ on disconnected system

   ```powershell
   #Requires -RunAsAdministrator
   $opsg = 'OfflinePowerShellGet'
   $offline = 'X:\offline'
   Install-PowerShellGetOffline -LocalFolder $offline\$opsg
   ```

* [Installing PowerShellGet on a disconnected system](https://docs.microsoft.com/en-us/powershell/scripting/gallery/how-to/working-with-local-psrepositories?view=powershell-7.1#installing-powershellget-on-a-disconnected-system)
