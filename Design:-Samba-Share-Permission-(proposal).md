权限状态如下分为三级；

# 打开共享 / 关闭共享

`打开共享`意味着这个共享文件夹在Windows浏览时可见，`关闭共享`意味着这个共享文件夹在Windows浏览时不可见；

> 关闭共享功能允许管理员暂时关闭文件夹共享，但不删除文件夹内容和相关用户和权限设置；

在Share模板中使用available属性控制；

## Option 1: 所有用户可读写

```
[ ]允许匿名用户（Windows内打开网络文件夹时无须登录）
[x]禁止匿名用户（Windows内打开网络文件夹需使用帐号密码登录）
```

> 允许匿名用户意味着所有接入网络的用户都可以访问该共享文件夹；如果网络内会有陌生访客访问，应该选择禁止匿名用户；如果网络内不会有陌生访客访问，可以选择允许匿名用户登录，优点是用户登录时不必输入用户名密码，使用更方便；

### 其他数据结构

无

## Option 2: 指定用户可读写，其他用户只读

```
[ ]允许匿名用户只读（Windows内打开网络文件夹时无须登录）
[x]禁止匿名用户只读（Windows内打开网络文件夹需使用帐号密码登录）
```
> 允许匿名用户意味着所有接入网络的用户都可以访问该共享文件夹；如果网络内会有陌生访客访问，应该选择禁止匿名用户；如果网络内不会有陌生访客访问，可以选择允许匿名用户登录，优点是用户登录时不必输入用户名密码，使用更方便；

### 其他数据结构

需提供读写用户列表

## Option 3: 指定用户可读写，指定用户只读，其他用户禁止访问，

所有用户需账号登录

### 其他数据结构

需提供读写用户列表和只读用户列表

# Share模板配置

### WORLD_RW_WITH_GUEST

```
guest ok = yes
read only = no
```

### WORLD_RW_WITHOUT_GUEST

待验证

```
guest ok = no
read only = no
invalid users = guest (???）
```

### GROUP_RW_OTHER_RO_WITH_GUEST

```
guest ok = yes
read only = yes
write list = +owner_group
```

### GROUP_RW_OTHER_RO_WITHOUT_GUEST

```
guest ok = no
read only = yes
write list = +owner_group
```

### GROUP_RW_GROUP_RO

```
guest ok = no
read only = yes
write list = +smbshare%%SID%%
valid users = +smbshare%%SID%% +smbshare%%SID%%ro
```

# 特别说明

如果选择Option 2：指定用户可读写，其他用户可读，允许匿名访问，在Windows上用户可直接打开该文件夹，但创建、修改、删除文件或文件夹时会报错，提示权限不够；

按照Windows术语，此时需要用户更换登录凭据，使用具有读写权限到用户名密码登录；

登录到方式有两种：对于普通用户，应鼠标右键选择共享文件夹，选择映射网络驱动器，在`映射网络驱动器`对话框中，勾选`使用其他凭据连接`，点击完成后会弹出登录对话框，要求输入用户名和密码；这是在该种配置下、Windows用户可以通过图形化界面修改登录帐号到唯一方法；

> **请前端工程师将以上说明写入页面的帮助，并配上Windows系统截图**

另外一种更换帐号登录方式只能给开发者使用，打开cmd窗口，输入：

```
net use <driveletter>: \\<server>\<sharename> /USER:<domain>\<username> <password> /PERSISTENT:YES
```

**REF:** http://superuser.com/questions/727944/accessing-a-windows-share-with-a-different-username
