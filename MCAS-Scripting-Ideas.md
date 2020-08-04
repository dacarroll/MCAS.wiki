### Using the Get-MCASDiscoveredAppUser function

```PowerShell
$CASCredential = Import-Clixml $PSScriptRoot\MCASCred.credential
$SnapShotStream = Get-MCASStream -Credential $CASCredential | Where-Object displayname -EQ 'Snapshot Report 2020-07-15'
$AllDiscoveredApps = Get-MCASDiscoveredApp -Credential $CASCredential -StreamId $SnapShotStream.Identity
$3rdPartyApps = $AllDiscoveredApps | Where-Object Name -NotLike "Microsoft*"

foreach ($OffendingApp in $3rdPartyApps) {
    $result = @()
    $result = Get-MCASDiscoveredAppUser -Credential $CASCredential -StreamId $SnapShotStream.Identity -AppID $OffendingApp.identity
    $result | Add-Member -MemberType NoteProperty -Name 'Application' -Value $OffendingApp.name
    $result
}
```

## Using the Get-MCASOAuthAppUser function

```PowerShell
Get-MCASOAuthApp | ForEach-Object { Get-MCASOAuthAppUser -OAuthAppID $_._id }
```



