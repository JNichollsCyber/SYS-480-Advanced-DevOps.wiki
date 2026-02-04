<img width="737" height="290" alt="{47F3DEC3-886B-4894-B684-B633904B6753}" src="https://github.com/user-attachments/assets/5d4e2cfe-eb5a-4a79-ae7f-077779d1fa76" />
<img width="934" height="595" alt="{031E460C-CFC4-4AA9-A69A-96AFFBE88C2D}" src="https://github.com/user-attachments/assets/e5f9c554-4760-4c7f-99f2-59a63ab32232" />
<img width="779" height="589" alt="{90A88E56-4E63-4984-8849-FE3CD59690AE}" src="https://github.com/user-attachments/assets/7bd55bbb-e7bf-423c-93b6-c65e6dfefedf" />
<img width="808" height="610" alt="{26F8D409-D3DB-4B42-BEFB-9589A30114DD}" src="https://github.com/user-attachments/assets/272da5ae-362a-49ad-99c5-ec827d17b563" />
<img width="799" height="610" alt="{FF343060-14B3-446C-94D7-C960B87D0F11}" src="https://github.com/user-attachments/assets/22ee2ced-4567-402b-8e53-9020d94f784c" />
<img width="1192" height="889" alt="{D2A6343C-D750-40B0-9CF6-A7DAF69C9B63}" src="https://github.com/user-attachments/assets/644557cd-fe75-4fc0-bcfd-2684bc07740c" />
<img width="371" height="141" alt="{33DA2722-0175-4F5E-ABF9-E24A85C4229C}" src="https://github.com/user-attachments/assets/06d4bf29-7cf8-4f50-90de-5c8b54e015b4" />
<img width="519" height="137" alt="{544EA272-0F49-49B2-84F8-0C5FF118FB9F}" src="https://github.com/user-attachments/assets/6b6239b7-cfc7-4f8a-9b52-43b01205f69f" />
<img width="1033" height="584" alt="{E9121417-9114-4B8B-A380-338C432A6CD7}" src="https://github.com/user-attachments/assets/be11bdd0-e302-4e05-9648-a243224e67f6" />
<img width="725" height="229" alt="{271B6308-222F-4CA6-BD4C-4476510BBA78}" src="https://github.com/user-attachments/assets/fd0916d9-7907-472d-9e35-d5b4fe1d82bc" />
<img width="1072" height="611" alt="{A7DDFA6B-A727-4656-A645-CEED4029E81A}" src="https://github.com/user-attachments/assets/3a006f70-b6a9-494b-9097-35bf864c26e4" />
<img width="632" height="301" alt="{9C136036-EABE-4CED-9119-5570E062F0C4}" src="https://github.com/user-attachments/assets/5ec34a54-d186-4bce-86a5-517dea5e7b2a" />

## Sysprep Script (Not Created By Me)

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
# a good time to complete via remote ssh
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\PowerShell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
#Write-Host "Create a deployer user. Enter Password"
#$pw = Read-Host -AsSecureString
#New-LocalUser -Name deployer -Password $pw -AccountNeverExpires -PasswordNeverExpires:$true
#Add-LocalGroupMember -Group Administrators -Member deployer
Write-Host "Pull down unattend.xml and then sysprep the box"
wget https://raw.githubusercontent.com/codybye/RangeControl/main/src/scripts/base-vm/windows/unattend.xml -OutFile C:\unattend.xml
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
Write-Host "Set Power to High Performance"
powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
```

<img width="488" height="386" alt="{A4688161-9A6A-4701-B437-3512772298F7}" src="https://github.com/user-attachments/assets/aba2d956-236d-401b-b218-ef1a29acb6a4" />
<img width="471" height="349" alt="{7B4062BE-B342-46D4-BBCC-45D7E2B4EFC8}" src="https://github.com/user-attachments/assets/d390ea0b-bb67-425e-8330-64ffa7b7b11f" />
<img width="467" height="538" alt="{0CDFBF66-7EA6-4664-933B-B0DF85BF4361}" src="https://github.com/user-attachments/assets/22916da5-eb34-415d-865c-aae644c58e11" />

<img width="512" height="319" alt="{EEB1FC58-A12D-4ACB-81CE-90C0BA0130CE}" src="https://github.com/user-attachments/assets/5d58534f-051b-45f6-ad20-223eccb08f03" />

## Powershell Commands

### Hostname
```
Rename-Computer -NewName "DC01-JNicholls" -Restart
```
```
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```
```
Install-ADDSForest -DomainName james.local
```
```
Add-DnsServerResourceRecordA -Name "vcenter01" -ZoneName "james.local" -IPv4Address "10.0.17.3"
```
```
Add-DnsServerResourceRecordA -Name "FW01-JNicholls" -ZoneName "james.local" -IPv4Address "10.0.17.2"
```
```
Add-DnsServerResourceRecordA -Name "MGMT01-JNicholls" -ZoneName "james.local" -IPv4Address "10.0.17.100"
```
```
Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "DC01-JNicholls.james.local"
```
```
Set-Service -Name TermService -StartupType Automatic -Status Running
```
```
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```
```
Get-Service -Name TermService
```
```
Install-WindowsFeature DHCP -IncludeManagementTools
```
```
Add-DhcpServerInDC -DnsName DC01-JNicholls
```
```
Restart-Service DHCPServer
```
```
Add-DhcpServerv4Scope -Name "LAN-10.0.17.0" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
```
```
Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -Router 10.0.17.2
```
```
Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -DnsServer 10.0.17.4
```
```
Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -DnsDomain "james.local"
```
```
$pw = Read-Host "Enter Secret" -AsSecureString
```
```
New-ADUser -Name "James Nicholls Admin" -SamAccountName "jnicholls-adm" -UserPrincipalName "jnicholls-adm@james.local" -AccountPassword $pw -Enabled $true
```
```
Add-ADGroupMember "Domain Admins" "yourname-adm"
```