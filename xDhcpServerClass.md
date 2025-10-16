## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **AddressFamily** | Key | String | Class address family. Currently needs to be IPv4 | `IPv4` |
| **AsciiData** | Key | String | Class Data, in ASCII format | |
| **Ensure** | Key | String | Whether the DHCP server Class should exist | `Present`, `Absent` |
| **Name** | Key | String | Class Name | |
| **Type** | Key | String | Class Type, Vendor or User | `Vendor`, `User` |
| **Description** | Write | String | Class Description | |

## Description

The xDhcpServerClass DSC resource manages vendor and user DHCP classes.

## Requirements

- Target machine must be running Windows Server 2012 R2 or later.
- Target machine must be running at minimum Windows PowerShell 5.0.

## Examples

### Example 1

This example creates a new DHCP Server class.

```powershell
configuration Example
{
    Import-DscResource -ModuleName 'PSDscResources' -ModuleVersion '2.12.0.0'
    Import-DscResource -moduleName 'DhcpServerDsc'

    WindowsFeature 'DHCP'
    {
        Name   = 'DHCP'
        Ensure = 'Present'
    }

    xDhcpServerClass 'VendorClass'
    {
        ensure        = 'Present'
        Name          = 'VendorClass'
        Type          = 'Vendor'
        AsciiData     = 'sampledata'
        AddressFamily = 'IPv4'
        Description   = 'Vendor Class Description'
    }
}
```



