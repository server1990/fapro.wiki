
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
| login success   | user login success           |
| login failed    | user login failure           |
| execute command | user execution command       |
| client exit     | client exit                  |
| handler error   | connection error             |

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
| login success         | user login success                 |
| login failed          | user login failure                 |
| credssp login success | successful login event for credssp |
| credssp login failed  | failure  login event for credssp   |
| execute command       | user execution command             |
| client exit           | client exit                        |
| handler error         | connection error                   |

# MYSQL
## parameters
| Name             | Type         | Description                                           | Example value                                           |
| ---------------- | ------------ | ----------------------------------------------------- | ------------------------------------------------------- |
| accounts         | string array | user accounts, each account format: username:password | ["root:123455"]
| db_name          | string       | database name string                                  | "shop "  |
| server_version   | string       | server version string                                 | "5.7.9"  
| system_variables | string array | system variables                                      | [ "datadir:/usr/local/var/mysql/" ]
| table_name       | string       | table name string                                     | "users"  


## log messages
| Message Name       | Description                  |
| -------------------| ---------------------------- |
| new conn           | new connection incomming     |
| login successfully | user login success           |
| login failed       | user login failure           |
| execute query      | user execution query         |
| close conn         | client close                 |


# HTTP
## parameters
| Name           | Type         | Description                                            | Example value                                           |
| -------------- | ------------ | ------------------------------------------------------ | ------------------------------------------------------- |
| body           | string       | body string                                            | "It works." |
| fs_path        | string       | httpfs path string                                     | "apachefs " |
| headers        | string array | header string                                          | ""  
| server_version | string       | server version string                                  | "Apache"                                   
| ssl            | bool         | need ssl to to execute commands? default:false         | false                                                                    


## log messages
| Message Name    | Description                  |
| --------------- | ---------------------------- |
| new conn        | new connection incomming     |
| request         | user request                 |
| client exit     | client exit                  |
| close conn      | client close                 |


# IMAP
## parameters
| Name                | Type         | Description                                           | Example value |
| ------------------- | ------------ | ----------------------------------------------------- | ------------------------------------------------------- |
| accounts            | string array | user accounts, each account format: username:password | ["admin:123456","guest:guest"] |
| allow_insecure_auth | bool         | allow insecure authentication?                        | false
| server              | string       | server version string                                 | "Dovecot"                                  
| ssl                 | bool         | need ssl to execute commands?    default:false        | false    


## log messages
| Message Name       | Description                  |
| -------------------| ---------------------------- |
| new conn           | new connection incomming     |
| user login ok      | user login success           |
| user login failed  | user login failure           |
| imap command       | user execution command       |
| close conn         | client close                 |
| exit               | client exit                |


# SMTP
## parameters
| Name     | Type         | Description                                           | Example value                                           |
| -------- | ------------ | ----------------------------------------------------- | ------------------------------------------------------- |
| accounts | string array | user accounts, each account format: username:password | ["admin:123455"]
| appname  | string       | server name string                                    | "ESMTP "
| auth     | bool         | need authentication to execute commands?              | false     
| banner   | string       | banner string                                         | "Postfix (Ubuntu)"  
| hostname | string       | hostname string                                       | "smtp.fapro.com"                                 
| ssl      | bool         | need ssl to execute commands? default:false           | false    
| timeout  | int          | timeout value                                         | 3  


## log messages
| Message Name       | Description                  |
| -------------------| ---------------------------- |
| new conn           | new connection incomming     |
| login successfully | user login success           |
| login failed       | user login failure           |
| new mail           | user send mail               |
| close conn         | client close                 |


# Telnet
## parameters
| Name     | Type   | Description                                 | Example value |
| -------- | ------ | ------------------------------------------- | ------------  |
| password | string | login password string                       | "123456"
| prompt   | string | telnet prompt string                        | "$ " 
| ssl      | bool   | need ssl to execute commands? default:false | false           


## log messages
| Message Name       | Description                  |
| -------------------| ---------------------------- |
| new conn           | new connection incomming     |
| login successfully | user login success           |
| login failed       | user login failure           |
| execute command    | user execution command       |
| close conn         | client close                 |

