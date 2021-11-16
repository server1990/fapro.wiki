
List the parameter configuration and log message information supported by each protocol.

[中文wiki](协议列表)

**Table of Contents**

- [DNS](#dns)
- [DCE/RPC](#dce/rpc)
- [EIP](#eip)
- [Elasticsearch](#elasticsearch)
- [FTP](#ftp)
- [HTTP](#http)
- [IEC 104](#iec-104)
- [Memcached](#memcache)
- [Modbus](#modbus)
- [MQTT](#mqtt)
- [MySQL](#mysql)
- [RDP](#rdp)
- [Redis](#redis)
- [S7](#s7)
- [SMB](#smb)
- [SMTP](#smtp)
- [SNMP](#snmp)
- [SSH](#ssh)
- [Telnet](#telnet)
- [VNC](#vnc)
- [IMAP](#imap)
- [TNS](#tns)








# SSH
## parameters
| Name           | Type         | Description                                                    | Example value                                           |
| -------------- | ------------ | -------------------------------------------------------------- | ------------------------------------------------------- |
| accounts       | string array | user accounts, each account format: username:password:home:uid | ["root:123455:/root:0", "user1:pass1234:/home/user1:1"] |
| prompt         | string       | shell prompt string                                            | "$ "                                                    |
| server_version | string       | ssh server version string                                      | "SSH-2.0-OpenSSH_7.4"                                   

## log messages
| Message Name    | Description                  |
| --------------- | ---------------------------- |
| new conn        | new connection incomming     |
| login success   | user login success event     |
| login failed    | user login failure event     |
| execute command | user execution command event |
| client exit     | client exit event            |
| handler error   | connection error event       |

# RDP 
## parameters
| Name        | Type         | Description                                                                      | Example value                   |
| ----------- | ------------ | -------------------------------------------------------------------------------- | ------------------------------- |
| domain_name | string       | rdp server name                                                                  | "DESKTOP"                       |
| accounts    | string array | user accounts, each account format: username:password                            | ["admin:123456", "guest:guest"] |
| sec_layer   | string       | security layer used by the server, supported value: "rdp", "credssp", "auto"     | "auto"                          |
| auth        | boolean      | can anyone view auth info? only works for security layer is "rdp", default:false | false                           |
| image       | string       | the image displayed when user login, relative to the "upload" folder.            | "rdp.jpg"                       


## log message

| Message Name          | Description                        |
| --------------------- | ---------------------------------- |
| new conn              | new connection incomming           |
| login success         | user login success event           |
| login failed          | user login failure event           |
| credssp login success | successful login event for credssp |
| credssp login failed  | failure  login event for credssp   |
| execute command       | user execution command event       |
| client exit           | client exit event                  |
| handler error         | connection error event             |

# MYSQL
## parameters
| Name             | Type         | Description                                           | Example value                                           |
| ---------------- | ------------ | ----------------------------------------------------- | ------------------------------------------------------- |
| accounts         | string array | user accounts, each account format: username:password | ["root:123455"]
| db_name          | string       | mysql database name string                            | "shop "  |
| server_version   | string       | mysql server version string                           | "5.7.9"  
| system_variables | string array | mysql system variables                                | [ "datadir:/usr/local/var/mysql/" ]
| table_name       | string       | mysql table name string                               | "users"  


## log messages
| Message Name       | Description                  |
| -------------------| ---------------------------- |
| new conn           | new connection incomming     |
| login successfully | user login success event     |
| login failed       | user login failure event     |
| execute query      | user execution query event   |
| close conn         | client close event           |


# HTTP
## parameters
| Name           | Type         | Description                                            | Example value                                           |
| -------------- | ------------ | ------------------------------------------------------ | ------------------------------------------------------- |
| body           | string       | http body string                                       | "It works." |
| fs_path        | string       | httpfs path string                                     | "apachefs " |
| headers        | string array | http headers string                                    | ""  
| server_version | string       | http server version string                             | "Apache"                                   
| ssl            | bool         | need ssl to to execute commands? default:false         | false                                                                    


## log messages
| Message Name    | Description                  |
| --------------- | ---------------------------- |
| new conn        | new connection incomming     |
| request         | user request event           |
| client exit     | client exit event            |
| close conn      | client close event           |


# IMAP
## parameters
| Name                | Type         | Description                                           | Example value |
| ------------------- | ------------ | ----------------------------------------------------- | ------------------------------------------------------- |
| accounts            | string array | user accounts, each account format: username:password | ["admin:123456","guest:guest"] |
| allow_insecure_auth | bool         | allow insecure authentication?                        | false
| server              | string       | imap server version string                            | "Dovecot"                                  
| ssl                 | bool         | need ssl to execute commands?    default:false        | false    


## log messages
| Message Name       | Description                  |
| -------------------| ---------------------------- |
| new conn           | new connection incomming     |
| user login ok      | user login success event     |
| user login failed  | user login failure event     |
| imap command       | user execution command event |
| close conn         | client close event           |
| exit               | client exit event            |


# SMTP
## parameters
| Name     | Type         | Description                                           | Example value                                           |
| -------- | ------------ | ----------------------------------------------------- | ------------------------------------------------------- |
| accounts | string array | user accounts, each account format: username:password | ["admin:123455"]
| appname  | string       | smtp server name string                               | "ESMTP "
| auth     | bool         | need authentication to execute commands?              | false     
| banner   | string       | smtp architectures string                             | "Postfix (Ubuntu)"  
| hostname | string       | smtp hostname string                                  | "smtp.fapro.com"                                 
| ssl      | bool         | need ssl to execute commands? default:false           | false    
| timeout  | int          | smtp timeout value                                    | 3  


## log messages
| Message Name       | Description                  |
| -------------------| ---------------------------- |
| new conn           | new connection incomming     |
| login successfully | user login success event     |
| login failed       | user login failure event     |
| new mail           | user send mail event         |
| close conn         | client close event           |


# Telnet
## parameters
| Name     | Type   | Description                                 | Example value |
| -------- | ------ | ------------------------------------------- | ------------  |
| password | string | login password string                       | "123456"
| prompt   | string | telnet prompt string                       | "$ " 
| ssl      | bool   | need ssl to execute commands? default:false | false           


## log messages
| Message Name       | Description                  |
| -------------------| ---------------------------- |
| new conn           | new connection incomming     |
| login successfully | user login success event     |
| ogin failed        | user login failure event     |
| execute command    | user execution command even  |
| close conn         | client close event           |

