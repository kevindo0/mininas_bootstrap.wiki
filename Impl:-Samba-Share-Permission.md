# Users

* admin
* guest
* 其他普通用户（非root, ftp等）

# Groups

* smbshare000 - smbshare099 共100个组，gid从10000-10099
* smbshare000ro - smbshare099ro 共100个组，gid从11000-11099
* smbshareuser组，gid=???

> admin用户是所有组成员
> smbshareuser包含所有用户，包括admin和guest

# Folders

在`/mnt/winsun/admin`目录下固定建立100个文件夹，名称为smbshare000-smbshare099

对smbshareXXX目录，其用户权限是：

`chown admin:smbshareXXX smbshareXXX`

所有smbshareXXX目录的setuid和setgid均需设置

```
chmod u+s smbshareXXX #TODO, not working for root at least
chmod g+s smbshareXXX
```








