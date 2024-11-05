# How to install vsix addin in a rootsufix

```cmd
"C:\Program Files\Microsoft Visual Studio\2022\Enterprise\Common7\IDE\VSIXInstaller.exe" /appidinstallpath:"C:\Program Files\Microsoft Visual Studio\2022\Enterprise\Common7\IDE\devenv.exe" /skuName:Enterprise /skuVersion:17.4.33110.190 /appidname:"Microsoft Visual Studio Enterprise 2020" /noep /rootSuffix:zen "Twizzar.VsAddin2022.0.22.0.vsix"
```

To find the skuversion run

```cmd
"%ProgramFiles(x86)%\Microsoft Visual Studio\Installer\vswhere.exe"
```
