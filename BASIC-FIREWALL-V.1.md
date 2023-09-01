## Firewall Filter
```
/ip firewall address-list
add address=202.150.158.158 list=allow-access-router
add address=202.150.128.42 list=allow-access-router
add address=202.150.128.65 list=allow-access-router
add address=202.150.128.65 list=allow-access-router
add address=202.150.128.166 list=allow-access-router

/ip firewall filter
add action=fasttrack-connection disabled=yes chain=forward comment=fast-track connection-state=established,related
add action=accept chain=input comment=allow-connection-to-router src-address-list=allow-access-router
add action=accept chain=input comment=allow-snmp protocol=udp dst-port=161
add action=accept chain=input comment=allow-icmp protocol=icmp
add action=drop disabled=yes chain=input comment=block-input-to-router
add action=accept chain=forward comment=allow-established-related-connection connection-state=established,related
add action=drop chain=forward comment=drop-invalid-connection connection-state=invalid log=yes log-prefix=invalid
add action=accept chain=forward comment=allow-ftp-ssh-telnet-from-specific-address dst-port=21-23 protocol=tcp src-address-list=allow-ftp-ssh-telnet
add action=accept chain=forward dst-address-list=allow-ftp-ssh-telnet dst-port=21-23 protocol=tcp
add action=drop chain=forward comment=block-bruteforce dst-port=21-23 protocol=tcp
add action=drop chain=forward comment=block-smtp-spammers connection-limit=30,32 dst-port=25 limit=50,5:packet protocol=tcp
add action=accept chain=forward comment=allow-smb-rdp dst-port=445,3389 protocol=tcp src-address-list=allow-smb-rdp
add action=accept chain=forward comment=allow-smb-rdp dst-port=445,3389 protocol=udp src-address-list=allow-smb-rdp
add action=accept chain=forward comment=allow-smb-rdp src-port=445,3389 protocol=tcp src-address-list=allow-smb-rdp
add action=accept chain=forward comment=allow-smb-rdp src-port=445,3389 protocol=udp src-address-list=allow-smb-rdp
add action=drop chain=forward comment=block-virus-ransomware dst-port=135-139,445,2214,3389,5678,7533,20004 protocol=udp
add action=drop chain=forward dst-port=135-139,445,2214,3389,5678,7533,20004 protocol=tcp
add action=drop chain=forward comment=block-scanning protocol=tcp psd=21,3s,3,1
add action=drop chain=forward protocol=udp psd=21,3s,3,1

```

## IP SERVICE
```
/ip service
set telnet disabled=yes
set ftp disabled=yes
set www disabled=yes
set ssh address=202.150.158.158/32,202.150.128.42/32 port=19882
set api disabled=yes
set winbox address=202.150.158.158/32,202.150.128.42/32 port=24434
set api-ssl disabled=yes

```

## AUTOBACKUP
### Autobackup Script
```
/system script
add dont-require-permissions=no name=comtronics-autobackup owner=cs5758 policy=ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon source="# Automated backup to external FTP Server\r\
    \n\r\
    \n# FTP configuration\r\
    \n:local ftphost \"202.150.151.14\"\r\
    \n:local ftpuser \"comnetbackup\"\r\
    \n:local ftppassword \"comnet5758!\"\r\
    \n:local ftppath \"/comnetbackup/mikrotik/pop\"\r\
    \n\r\
    \n# Months array\r\
    \n:local months (\"jan\",\"feb\",\"mar\",\"apr\",\"may\",\"jun\",\"jul\",\"aug\",\"sep\",\"oct\",\"nov\",\"dec\");\r\
    \n\r\
    \n# Get Date\r\
    \n:local ds [/system clock get date]\r\
    \n# set \$ds to format DD-MM-YYYY\r\
    \n:set ds ([:pick \$ds 4 6].[:pick \$ds 0 3].[:pick \$ds 7 11])\r\
    \n\r\
    \n# file name for system backup - file name will be date-time-backup-servername.backup\r\
    \n:local fname1 (\"/backup-\".\$ds.\"-\".[/system identity get name].\".backup\")\r\
    \n# file name for config export - file name will be date-time-backup-servername.rsc\r\
    \n:local fname2 (\"/backup-\".\$ds.\"-\".[/system identity get name].\".rsc\")\r\
    \n\r\
    \n# Backup the data\r\
    \n:log info message=\"+++++++++++++++++++++++++++++++++++++++++++++++++++++\";\r\
    \n:log info message=\"===> Generating backup now begin\";\r\
    \n/system backup save name=\$fname1\r\
    \n:log info message=\"===> Generate system backup finished\";\r\
    \n/export compact file=\$fname2\r\
    \n:log info message=\"===> Generate export file finished\";\r\
    \n\r\
    \n# Upload the system backup\r\
    \n:log info message=\"===> Uploading system backup\"\r\
    \n/tool fetch address=\"\$ftphost\" src-path=\$fname1 user=\"\$ftpuser\" mode=ftp password=\"\$ftppassword\" dst-path=\"\$ftppath/\$fname1\" upload=yes\r\
    \n# Upload the config export\r\
    \n:log info message=\"===> Uploading export file\"\r\
    \n/tool fetch address=\"\$ftphost\" src-path=\$fname2 user=\"\$ftpuser\" mode=ftp password=\"\$ftppassword\" dst-path=\"\$ftppath/\$fname2\" upload=yes\r\
    \n\r\
    \n# Delay time to finish the upload - increase it if your backup file is big\r\
    \n:delay 60s;\r\
    \n# Find file name start with backup- then remove\r\
    \n:foreach i in=[/file find] do={ :if ([:typeof [:find [/file get \$i name] \"backup-\"]]!=\"nil\") do={/file remove \$i}; }\r\
    \n:log info message=\"===> The backup configuration is complete and successfully uploaded to the ftp server\";\r\
    \n:log info message=\"+++++++++++++++++++++++++++++++++++++++++++++++++++++\";\r\
    \n\r\
    \n/tool e-mail send to=noc@com.net.id start-tls=yes subject=\"[Notification] : Backup Completed - \$[/system identity get name]\" body=\"Backup details : \$[/system clock get date] - \$[/system clock get time] \$fname1 & \$fname2.\""

```
### Autobackup Scheduler
Run every 2 Weeks
```
/system scheduler
add interval=2w name=comtronics-autobackup on-event=comtronics-autobackup policy=ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon start-date=apr/01/2020 start-time=02:00:00

```