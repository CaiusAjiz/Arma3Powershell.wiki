Arma3Powershell is a module published to help reduce the effort and time it takes to create Windows-based Arma3 Servers. The Powershell Gallery page is [here](https://www.powershellgallery.com/packages/Arma3PowerShell/).

### Arma3Powershell can:

* Create Servers with minimal effort (multiple Arma3 Servers on the same device are supported.)
* Update Arma3 servers created by Arma3Powershell.
* Download and install mods from the [Steam Workshop](https://github.com/CaiusAjiz/Arma3Powershell/wiki)

### To get started:

* [Ensure the dedicated server prerequisites are installed](https://github.com/CaiusAjiz/Arma3Powershell/wiki#ensure-the-dedicated-server-prerequesites-are-installed)
* [Install the PowerShell module](https://github.com/CaiusAjiz/Arma3Powershell/wiki#install-the-powershell-module)
* [Create an Arma3 Server with New-Arma3Server](https://github.com/CaiusAjiz/Arma3Powershell/wiki#create-an-arma3-server-with-new-arma3server)
* [Run the server](https://github.com/CaiusAjiz/Arma3Powershell/wiki#run-the-server)


### Ensure the dedicated server prerequesites are installed
[Install DirectX](https://www.microsoft.com/en-ca/download/details.aspx?id=35) - Otherwise you get a set of XAPOFX1_5.dll is missing errors at server start.

[Install Visual C++ redist](https://www.microsoft.com/en-us/download/details.aspx?id=40784) - Otherwise you get VCOMP120.DLL was not found errors at server start.

### Install the PowerShell module
Open Powershell and run `Install-Module -Name Arma3Powershell`

![](https://raw.githubusercontent.com/CaiusAjiz/Arma3Powershell/Documentation/Images/Install_The_PowerShell_Module.gif)

### Create an Arma3 Server with New-Arma3Server

### Run the server