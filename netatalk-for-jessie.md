1.create a new dir under disk volume(/mnt/wisnuc/timemachine),the owner is **test10**    
for example:create a new dir(12345)  /mnt/wisnuc/timemachine/**12345**
```
mkdir /mnt/wisnuc/timemachine/12345
```
2.modify permission:
```
chmod 0700 /mnt/wisnuc/timemachine/12345
```
3.change the owner and group:
```
chown test10:test10 /mnt/wisnuc/timemachine/12345
```
4.parent folder keep the default permission  
5.modiry configureation file:    **/usr/local/etc/afp.conf** 