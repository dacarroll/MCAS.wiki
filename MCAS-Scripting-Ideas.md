### Using the Get-MCASDiscoveredAppUser function

```PowerShell
$CASCredential = Import-Clixml $PSScriptRoot\MCASCred.credential
$SnapShotStream = Get-MCASStream -Credential $CASCredential | Where-Object displayname -EQ 'Snapshot Report 2020-07-15'
$AllDiscoveredApps = Get-MCASDiscoveredApp -Credential $CASCredential -StreamId $SnapShotStream.Identity
$3rdPartyApps = $AllDiscoveredApps | Where-Object Name -NotMatch "Microsoft*"

$AllOffenders = foreach ($OffendingApp in $3rdPartyApps) {
    $result = @()
    $result = Get-MCASDiscoveredAppUser -Credential $CASCredential -StreamId $SnapShotStream.Identity -AppID $OffendingApp.identity
    $result | Add-Member -MemberType NoteProperty -Name 'Application' -Value $OffendingApp.name
    $result
}
# Then there are various ways to filter this data. For example:

# To group the data by application
$AllOffenders | Group-Object Application

Count Name                      Group
----- ----                      -----
   13 Accenture                 {@{name=Tripp@contoso.com; entityType=1; trafficUploadedBytes=2; trafficTotalBytes=282; trafficTotalEvents=1;
   15 Adobe                     {@{name=Patricia@contoso.com; entityType=1; trafficUploadedBytes=406; trafficTotalBytes=37280; trafficTotalEvents=1;

# To show users of a specific application
$AllOffenders | Where Application -EQ 'Yammer' | Select Name, Application, trafficTotalEvents

name                Application trafficTotalEvents
----                ----------- ------------------
Leo@contoso.com     Yammer                       1
Abril@fabrikam.com  Yammer                       1
Mallory@contoso.com Yammer                       1
```

## Filtering results of Get-MCASOAuthApp

```PowerShell
$AllOAuthApps = Get-MCASOAuthApp
$NotFirstParty = $AllOAuthApps | 
    Where publisher -NotMatch 'Microsoft' | 
    Select appName, _id, publisher, userCount, userInstallationCount, @{l='firstInstalled';e={(ConvertFrom-MCASTimestamp $_.firstInstalled)}} 

appName    _id                      publisher  userCount userInstallationCount firstInstalled
-------    ---                      ---------  --------- --------------------- --------------
Smartsheet 5f2850aa9071dda31ea1def3 smartsheet         2                     2 8/3/2020 1:03:30 PM
calendly   5f2841779071dda31ef18f04 Calendly           1                     1 8/3/2020 12:34:06 PM
```

## Using the Get-MCASOAuthAppUser function

```PowerShell
Get-MCASOAuthApp | ForEach-Object { Get-MCASOAuthAppUser -OAuthAppID $_._id }

UserID                              UserDisplayName IsAdmin ApplicationName
------                              --------------- ------- ---------------
nestorw@contoso.com Nestor Wilke       True Smartsheet
pattif@contoso.com  Patti Fernandez   False Smartsheet
pattif@contoso.com  Patti Fernandez   False calendly
```

## Exporting Get-MCASOAuthAppUser to CSV

```PowerShell
Get-MCASOAuthApp | ForEach-Object { Get-MCASOAuthAppUser -OAuthAppID $_._id } | Export-Csv -path C:\Temp\NotFirstPartyAppUsers.csv
```

