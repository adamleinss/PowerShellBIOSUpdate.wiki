This is a quick and dirty script for PSADT (http://psappdeploytoolkit.com/) to deploy BIOS updates relating to Intel's Meltdown/Spectre vulnerability.

PSADT is designed to be used in SCCM deployments, however, it is agnostic enough that it should be able to used with any software management solution such as PDQ Deploy.

Main drivers in this script:

* Get-WmiObject Win32_ComputerSystem
* Get-WmiObject Win32_BIOS

Using a Lenovo M900 as an example:

    PS C:\_PUBLIC_REPO> Get-WmiObject Win32_ComputerSystem


    Domain              : XXXXXXXXX
    Manufacturer        : LENOVO
    Model               : 10FM0026US
    Name                : XXXXXXXXX
    PrimaryOwnerName    : ACME
    TotalPhysicalMemory : 8478724096

    PS C:\_PUBLIC_REPO> Get-WmiObject Win32_BIOS


    SMBIOSBIOSVersion : FWKT86A  
    Manufacturer      : LENOVO
    Name              : FWKT86A  
    SerialNumber      : XXXXXXX
    Version           : LENOVO - 1860

    if (($ComputerModel -eq '10FM0026US') -and ($FirmwareUpdateRan -eq 'FALSE') -and ($BIOSVersion -lt 'FWKT86A'))

    { $Response = Show-InstallationPrompt -Message 'Executing BIOS update...please close all apps' -ButtonRightText 
    'Cancel' -ButtonLeftText 'Continue' -Timeout 600
              if ($Response -eq 'Cancel') { exit 12345 }

              New-Item -Path HKLM:SOFTWARE -Name ACMEDesktop -Force
              Set-ItemProperty -Path HKLM:SOFTWARE\ACMEDesktop -Name MeltdownFirmwareFix -Value "Yes" -Type String

              set-location $dirfiles\M900
              start-process flash.cmd -ArgumentList '/quiet' -Wait -PassThru
              $FirmwareUpdateRan = 'TRUE'
            }


