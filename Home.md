cd C:/Users/Administrator/Downloads
powershell -command "& {iwr https://www.microsoft.com/web/handlers/webpi.ashx?command=getinstallerredirect'&'appid=urlrewrite2 -OutFile urlrewrite2.exe}"


New-Item c:/msi -Type Directory
Invoke-WebRequest ‘https://download.microsoft.com/download/8/4/9/849DBCF2-DFD9-49F5-9A19-9AEE5B29341A/WebPlatformInstaller_x64_en-US.msi’ -OutFile c:/msi/WebPlatformInstaller_amd64_en-US.msi
Start-Process ‘c:/msi/WebPlatformInstaller_amd64_en-US.msi’ ‘/qn’ -PassThru | Wait-Process
cd ‘C:/Program Files/Microsoft/Web Platform Installer’
$pathargs = {WebpiCmd.exe /Install /Products:’UrlRewrite2′ /AcceptEULA /Log:c:/msi/WebpiCmd.log}
Invoke-Command -ScriptBlock $pathargs
