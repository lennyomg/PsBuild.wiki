A few code samples for common scenarios.

- [Disable the script](#disable-the-script)
- [Environment variables](#environment-variables)
- [Multiple projects](#multiple-projects)
- [Copy the output file to the existing directory](#copy-the-output-file-to-the-existing-directory)
- [Copy multiple files to use with Remote Debugger](#copy-multiple-files-to-use-with-remote-debugger)
- [Restart IIS on a remote machine](#restart-iis-on-a-remote-machine)
- [Update GAC on a remote machine](#update-gac-on-a-remote-machine)
- [DTE](#dte)

### Disable the script

To disable the script just add [return](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_return) at the very first line.

```powershell
return
```

### Environment variables

Show all environment variables and available MSBuild properties.

```powershell
dir env:
```

### Multiple projects

Use [Switch](https://docs.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-switch).

```powershell
switch ($env:ProjectName)
{
    "ProjectName1" { Write-Host "Project1 in $env:TargetDir" }
    "ProjectName2" { Write-Host "Project2 in $env:TargetDir" }
}
```

### Copy the output file to the existing directory

```powershell
$CopyItemArgs = @{
    Path        = "$env:TargetDir\*"
    Destination = "C:\Program Files\ProductName"
    Force       = $true
    PassThru    = $true
}

switch($env:ProjectName)
{
    "ProjectName.App" { Copy-Item @CopyItemArgs -Include "$_.exe" | % { $_.FullName } }
    "ProjectName.Sdk" { Copy-Item @CopyItemArgs -Include "$_.dll" | % { $_.FullName } }
}
```

More about [splatting](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_splatting).

### Copy multiple files to use with Remote Debugger

```powershell
$CopyItemArgs = @{
    Path        = "$env:TargetDir\*"
    Destination = "\\192.168.50.1\C$\$env:TargetDirNoRoot"
    Include     = @("*.dll", "*.exe", "*.json")
    Recurse     = $true
    Force       = $true
    PassThru    = $true
}

$MkDirArgs = @{
    Path  = $CopyItemArgs.Destination
    Force = $true
}

MkDir @MkDirArgs > $null; Copy-Item @CopyItemArgs | % { $_.FullName }
```

### Restart IIS on a remote machine

```powershell
$InvokeCommandArgs = @{
    ComputerName   = '192.168.50.1'
    Authentication = 'Kerberos'
    Credential     = Get-StoredCredential -Target '192.168.50.1'
}

Invoke-Command @InvokeCommandArgs { & {iisreset} > $null; "iisreset" }
```

Install [PowerShell Credential Manager](https://github.com/davotronic5000/PowerShell_Credential_Manager) to access stored credentials.

### Update GAC on a remote machine

```powershell
$InvokeCommandArgs = @{
    ComputerName   = '192.168.50.1'
    Authentication = 'Kerberos'
    Credential     = Get-StoredCredential -Target '192.168.50.1'
}
	
$GacFiles = @(
    "$env:TargetDir\GacAssembly.Sdk.dll"
    "$env:TargetDir\GacAssembly.Plugin.dll"
)
	
Invoke-Command @InvokeCommandArgs `
{
    Add-Type -AssemblyName System.EnterpriseServices 
    $p = New-Object System.EnterpriseServices.Internal.Publish
    $using:GacFiles | % { $p.GacRemove($_);  "gac-: $_" }
    $using:GacFiles | % { $p.GacInstall($_); "gac+: $_" }
}
```

Install [PowerShell Credential Manager](https://github.com/davotronic5000/PowerShell_Credential_Manager) to access stored credentials.

### DTE

Get the corresponding [DTE](https://docs.microsoft.com/en-us/dotnet/api/envdte.dte) instance. [Pscx](https://github.com/Pscx/Pscx) is required.

```powershell
$sln = Get-RunningObject -Name $env:SolutionPath
Write-Host $sln.Dte.Solution.SolutionBuild.StartupProjects
```	