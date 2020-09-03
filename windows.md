## versions

* show windows build info
    ```powershell
    cmd.exe /c ver
    ```

## maximum path length

* [Maximum Path Length Limitation](https://docs.microsoft.com/en-us/windows/win32/fileio/naming-a-file#maximum-path-length-limitation)
   * MAX_PATH: 260 characters (drive letter, colon, backslash, up-to-256-character path, NUL)
   * [GetVolumeInformation](https://docs.microsoft.com/en-us/windows/desktop/api/FileAPI/nf-fileapi-getvolumeinformationa) function:  `lpMaximumComponentLength`: sometimes 255, sometimes 32767
   * `\\?\` prefix trick: 32767
   * "relative paths are always limited to a total of MAX_PATH characters"
* [Enable Long Paths in Windows 10, Version 1607, and Later](https://docs.microsoft.com/en-us/windows/win32/fileio/naming-a-file#enable-long-paths-in-windows-10-version-1607-and-later)
   * `HKLM\SYSTEM\CurrentControlSet\Control\FileSystem LongPathsEnabled`: 1(DWORD) (probably requires reboot)
   * `longPathAware` in each application manifest
      ```xml
      <application xmlns="urn:schemas-microsoft-com:asm.v3">
       <windowsSettings xmlns:ws2="http://schemas.microsoft.com/SMI/2016/WindowsSettings">
        <ws2:longPathAware>true</ws2:longPathAware>
       </windowsSettings>
      </application>
      ```