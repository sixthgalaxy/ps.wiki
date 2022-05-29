`cd C:/Users/Administrator/Downloads

powershell -command "& {iwr https://www.microsoft.com/web/handlers/webpi.ashx?command=getinstallerredirect'&'appid=urlrewrite2 -OutFile urlrewrite2.exe}"


New-Item c:/msi -Type Directory
Invoke-WebRequest ‘https://download.microsoft.com/download/8/4/9/849DBCF2-DFD9-49F5-9A19-9AEE5B29341A/WebPlatformInstaller_x64_en-US.msi’ -OutFile c:/msi/WebPlatformInstaller_amd64_en-US.msi
Start-Process ‘c:/msi/WebPlatformInstaller_amd64_en-US.msi’ ‘/qn’ -PassThru | Wait-Process
cd ‘C:/Program Files/Microsoft/Web Platform Installer’
$pathargs = {WebpiCmd.exe /Install /Products:’UrlRewrite2′ /AcceptEULA /Log:c:/msi/WebpiCmd.log}
Invoke-Command -ScriptBlock $pathargs


------Install-----
packages:
  msi:
    mysql: https://dev.mysql.com/get/Downloads/Connector-Net/mysql-connector-net-8.0.11.msi
    awscli: https://awscli.amazonaws.com/AWSCLIV2.msi
sources:  
  "C:/Users/Administrator/Downloads": https://releases.hashicorp.com/terraform/1.2.1/terraform_1.2.1_windows_386.zip

commands:
        run_my_script: 
              command: powershell -command "& {iwr https://www.microsoft.com/web/handlers/webpi.ashx?command=getinstallerredirect'&'appid=urlrewrite2 -OutFile urlrewrite2.exe}"
              
`