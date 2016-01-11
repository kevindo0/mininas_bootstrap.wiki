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
```
[Global]
	ivol preset = default_for_all_vol
	log file = /var/log/netatalk.log
[default_for_all_volumes]
    file perm = 0700
	directory perm = 0700
[Homes]
	basedir regex = /mnt
[%%TM_FOLDER_NAME%%]                              //display name of mac client
	path = %%TM_FOLDER_PATH%%                 //the path of directory
	time machine = yes
	vol size limit = %%TM_FOLDER_SIZE%%       //the space for this directory
```
6./etc/mininas/data/configs/afp.json
```
{
	"share":
	[	
		{
			"TM_FOLDER_NAME":"",
			"TM_FOLDER_PATH":"",
			"TM_FOLDER_SIZE":"",
                        "TM_FOLDER_UUID":""
		}
	]
}

```
7、templete is **/mininas/templates/netatalk/global** and **/mininas/templates/netatalk/share**  
8、json file is **/etc/mininas/data/configs/netatalk.json**  
9、then restart the program:   
```
systemctl restart netatalk.service
```