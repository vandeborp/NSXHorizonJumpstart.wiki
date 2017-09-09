# Modules
For using PowerShell you will need the VMware.PowerShell module. -> Install-Module -Name VMware.PowerShell  
For using PowerNSX you will need the PowerNSX module. -> Install-Module -Name PowerNSX  

The script also requires PSYaml module. This module is included and called in the script.  

# Connections
The script connects via the vCenter and uses SSO credentials.  
This SSO user must have permissions in vCenter and NSX manager specifically.

# Flow
Script currently does:  
  - Check for yml file  
  - read contents of yml file  
  - Get input user for connecting to vCenter  
  - Connect  
  - Loop through Firewall services and checks if they exist (Get-NsxService)
  - Log actions (can be turned of in settings part)  
  - Add services to NSX if they do not exist (New-NsxService)