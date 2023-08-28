## Firewall Filter
```
/ip firewall filter
add action=fasttrack-connection chain=forward comment=fast-track connection-state=established,related
add action=accept chain=forward comment=allow-established-related-connection connection-state=established,related
add action=drop chain=forward comment=drop-invalid-connection connection-state=invalid log=yes log-prefix=invalid
add action=accept chain=forward comment=allow-ftp-ssh-telnet-from-specific-address dst-port=21-23 protocol=tcp src-address-list=allow-ftp-ssh-telnet
add action=accept chain=forward dst-address-list=allow-ftp-ssh-telnet dst-port=21-23 protocol=tcp
add action=drop chain=forward comment=block-bruteforce dst-port=21-23 protocol=tcp
add action=drop chain=forward comment=block-smtp-spammers connection-limit=30,32 dst-port=25 limit=50,5:packet protocol=tcp
add action=accept chain=forward comment=allow-smb-rdp dst-port=445,3389 protocol=udp src-address-list=allow-smb-rdp
add action=drop chain=forward comment=block-virus-ransomware dst-port=135-139,445,2214,3389,5678,7533,20004 protocol=udp
add action=drop chain=forward dst-port=135-139,445,2214,3389,5678,7533,20004 protocol=tcp
add action=drop chain=forward comment=block-scanning protocol=tcp psd=21,3s,3,1
add action=drop chain=forward protocol=udp psd=21,3s,3,1
```

## IP Service
```
/ip service
set telnet disabled=yes
set ftp disabled=yes
set www address=202.150.158.158/32,202.150.128.42/32 port=8099
set ssh address=202.150.158.158/32,202.150.128.42/32 port=19887
set api disabled=yes
set winbox address=202.150.158.158/32,202.150.128.42/32 port=19882
set api-ssl disabled=yes
```
