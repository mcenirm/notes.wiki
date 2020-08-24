## boot options for "Yes Hyper-V" and "No Hyper-V"

virtualbox does not work under hyper-v (or vice versa?)

Requires administrator powershell:
```powershell
bcdedit.exe /set "{current}" hypervisorlaunchtype Auto
bcdedit.exe /copy "{current}" /d "Yes Hyper-V - Windows 10"
bcdedit.exe /set "{current}" hypervisorlaunchtype Off
bcdedit.exe /set "{current}" description "No Hyper-V - Windows 10"
bcdedit.exe /default "{current}"
```
