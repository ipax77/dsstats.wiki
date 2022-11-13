# How to create a link to start SC2 and dsstats with one click

If you don’t want to babysit the dsstats app this will provide a solution to start SC2 and the app with a shortcut on your desktop.

This is madness to setup but if you realy want it here is how you get it.

## Prerequisites

* Installed [sc2dsstats.maui](https://github.com/ipax77/dsstats)
* [Powershell](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.3) (should be the default terminal)
* Installed SC2 with execution path ```C:\Program Files (x86)\StarCraft II\StarCraft II.exe```

## Allow AllSigned script-execution

By default Windows restricts the execution of powershell-scrpts due to security reasons. You have to allow [AllSigned](https://learn.microsoft.com/de-de/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.3#allsigned) certificates to execute.

* Open powershell as administrator (open the Start Menu, search for "PowerShell," then right-click the result and click "Run as Administrator")
* In the admin-terminal execute the following command: ```Set-ExecutionPolicy -ExecutionPolicy AllSigned```
* Confirm the change

## Create the script

Create a textfile on your desktop and name it ```dsstatsSC2.ps1``` - open it with your favorite text-editor e.g. notepad and copy and save the following text (including the comment section)
**make sure that the last line has a newline (enter) so that the total lines is 44**

```
$oPackage=Get-AppxPackage sc2dsstats.maui
$AppManifest=Get-Content ([System.IO.Path]::Combine($oPackage.InstallLocation,"AppxManifest.xml"))
$PackageFamilyName=$oPackage.PackageFamilyName

# $AppId=$AppManifest.Package.Applications.Application.GetAttribute("Id")
# Start-Process -FilePath "explorer.exe" ([String]::Format("shell:appsFolder\{0}!{1}",$PackageFamilyName,$AppId))

Start-Process -FilePath "explorer.exe" ([String]::Format("shell:appsFolder\{0}!{1}",$PackageFamilyName,"App"))
Start-Process -FilePath "C:\Program Files (x86)\StarCraft II\StarCraft II.exe"

# SIG # Begin signature block
# MIIFoAYJKoZIhvcNAQcCoIIFkTCCBY0CAQExDzANBglghkgBZQMEAgEFADB5Bgor
# BgEEAYI3AgEEoGswaTA0BgorBgEEAYI3AgEeMCYCAwEAAAQQH8w7YFlLCE63JNLG
# KX7zUQIBAAIBAAIBAAIBAAIBADAxMA0GCWCGSAFlAwQCAQUABCDB5MVDK9fURQwL
# qamQlB0doRLVlhDrzPPdQAupa/r0MqCCAxYwggMSMIIB+qADAgECAhBRiK6Sco9O
# vUwYbpM5x03bMA0GCSqGSIb3DQEBCwUAMBoxGDAWBgNVBAMMD3BheDc3QHBheDc3
# Lm9yZzAeFw0yMjExMDkxMTM3NDFaFw0yNTExMDkxMTQ3NDFaMBoxGDAWBgNVBAMM
# D3BheDc3QHBheDc3Lm9yZzCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEB
# AOjYgGKafnNsM+CKpFSQmfApAddWM0WA3ZH+eO7pt/ylNxgrP8mrknlu4AaFSGK8
# Tz2svQ9qCpx5lBTVCmu/GAwmMCa2UMv/L9IYb7HgsuEqfaeCDP8lwisxCzh5MYVo
# i8zH6vA9wSnabw8HSkau/jBsGri+MghgI55/DqlD0i2gIGPnApFrkWCljax3Slmz
# k6gE9p8NvClb7/NRgWTLSs8uNBCED1IAhAFn0CoTFia3UQ/mUwKvFQQwYyFGdMQg
# MdbSyyVt2pv7LR0YUt7rTJOmjCL+mYKu6ESZV0ZWCSuwGGg4yvTblc531ZXq1BOx
# 64+GFoqwzWXk/vcIaOfi57ECAwEAAaNUMFIwDgYDVR0PAQH/BAQDAgeAMBMGA1Ud
# JQQMMAoGCCsGAQUFBwMDMAwGA1UdEwEB/wQCMAAwHQYDVR0OBBYEFKTubvHdORne
# BGLqCWzdL9eocX4mMA0GCSqGSIb3DQEBCwUAA4IBAQBus5eIEtOjAWeHFMD2C5BG
# aHSUXXpuz1AknZ/I1Gg6EeRaok3G2VnhtvVmX274EJpmpxpTGZL2mgy+V7gdfVwN
# dWifx/zWPjp0cKjodC8rHARfROnJgAHJ20dxHriUm+SQb9UxrBH28t9lJpm064Lk
# gwz4/Ac6kcOvVZUPfm1miT7/aJ/R+r6Ba2nHTU+N73VsYwarlizpyHZ1Br3gDM/f
# vwqPicc3+JO1AXW8WB3BjQj8xjUTTHO5XEJ5f32g09atgReAhG6iiojob2jmokl3
# pwuRGKpdZnNMQM9DyJtqn+robo8P47XiIYPJDcU52LwkcjhalqTvzUBVI20Sx9X1
# MYIB4DCCAdwCAQEwLjAaMRgwFgYDVQQDDA9wYXg3N0BwYXg3Ny5vcmcCEFGIrpJy
# j069TBhukznHTdswDQYJYIZIAWUDBAIBBQCggYQwGAYKKwYBBAGCNwIBDDEKMAig
# AoAAoQKAADAZBgkqhkiG9w0BCQMxDAYKKwYBBAGCNwIBBDAcBgorBgEEAYI3AgEL
# MQ4wDAYKKwYBBAGCNwIBFTAvBgkqhkiG9w0BCQQxIgQgiRMkJfI1ak6LEASI8G/G
# YVjlFki73MHa+b7Ki4ztYTcwDQYJKoZIhvcNAQEBBQAEggEAfvnbt83o9I8v7sAJ
# Jvv0+GManmHIl9sT4V7ib9RlWPsSlIie30K9Ik2e6YisQO1K9XPSr19SGUcbWQn5
# s0FkWjFGdjkX2uipZTG6CYFXKdXVOqSwO9JbIA4qhKt332zG4m/H75AaZZwXIi3j
# qihfKY8ZpPtUPjg6fkt7I2hquZ2ePnRK/OBJW7DR7XYGwEZiAABjc7cFpIPMF2F9
# y5wy5GOrMfRXSgPjehJlsX3QGb68DqgtkVJTVjGVwj/+aXbR38aVOMQkq2EGDNHz
# sgxEHMIF94zYW3db51bAoXSbq9s7yRcENjwRuP6IB5nq+cyxvlmiDImsma4Fdh7Q
# FCUQ5A==
# SIG # End signature block


```

## Create the link

* Create a new link on your desktop ("Right click on an empty space on your desktop and choose New -> Link)
* Enter the following location - replace ```pax77``` with your username ```C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -command "& 'C:\Users\pax77\Desktop\dsstatsSC2.ps1'"```
* Name the link e.g. ```dsstatsSC2```
* If you want you can change the icon for the shortcut (right-click or press-and-hold on the shortcut, and then click or tap on Properties from its contextual menu. In the Web Document tab, press the Change Icon button)
* With the first double click you will be asked if you want to allow to run the script - choose ```Always``` if you don't want to be asked every time.