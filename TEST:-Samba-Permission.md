# 设计

有两个组：smbshare000, smbshare000ro

有四个用户：admin, gauguin, vangogh, davinci

admin是smbshare000和smbshare000ro组成员
gauguin是smbshare000组成员
vangogh是smbshare000ro组成员
davinci不是上述两个组的成员

所有用户都是samba用户

```
root@winsuntech:/# getent group smbshare000
smbshare000:x:10000:admin,gauguin
root@winsuntech:/# getent group smbshare000ro
smbshare000ro:x:11000:admin,vangogh
root@winsuntech:/# pdbedit -L
admin:1000:
gauguin:1002:
davinci:1004:
root:0:root
vangogh:1003:
```

# 预期

在用户访问`\\LEWIS`时，可看到`test`共享文件夹；

用户可选择使用admin, gauguin, vangogh, davinci等帐号登录，权限结果应该为：

* admin可以登录，有读写权限
* gauguin可以登录，有读写权限
* vangogh可以登录，只读权限
* davinci被拒绝登录

# Auto Home

在下述配置文件中因添加了`[homes]` section，成功登录的用户可以看到自己的动态home文件夹，`admin`/`gauguin`/`vangogh`均可成功登录，可看到以用户名命名的文件夹，为Samba根据smb.conf的homes配置自动生成（称autohome）；davinci无法完成一次正常登录，故无法看到autohome文件夹；

# 配置文件

```
[global]
  workgroup = WORKGROUP
  netbios name = LEWIS
  server string = %h server (Samba, Ubuntu)
  dns proxy = no
  log file = /var/log/samba/log.%m
  max log size = 1000
  syslog = 0
  panic action = /usr/share/samba/panic-action %d
  server role = standalone server

  passdb backend = tdbsam
  obey pam restrictions = yes
  unix password sync = yes
  passwd program = /usr/bin/passwd %u
  passwd chat = *Enter\snew\s*\spassword:* %n\n *Retype\snew\s*\spassword:* %n\n *password\supdated\ssuccessfully* .
  pam password change = yes

  # usershare allow guests = yes
  # public = yes
  map to guest = Bad User
  security = user
  guest account = smb_guest

[homes]
  comment = Home Directory
  browseable = no
  read only = no
  create mask = 0775
  directory mask = 0775
  valid users = %S

[test]
  comment = nothing
  path = /mnt/winsun/smbshare000
  available = yes
  ready only = yes
  force user = admin
  force group = smbshare000
  valid users = +smbshare000 +smbshare000ro
  write list = +smbshare000

  # guest ok has no effect if valid users is set
```

# 其他

Windows上，删除登录凭据的办法是：

先关闭文件浏览器，然后打开cmd，执行：

```
net use \\LEWIS\test /delete
klist purge
```

不是每次都能成功删除，如果不成功请重启windows。