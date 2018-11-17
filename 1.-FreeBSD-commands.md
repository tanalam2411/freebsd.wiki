1) [Add user to wheel group](https://www.garron.me/en/bits/switch-access-get-root-freebsd.html)

`# pw groupmod wheel -m [user]`

Needed if you want to switch from normal user to root

2) List all users

```
awk -F":" '{print $1}' /etc/passwd
awk -F":" '{print $1}' /etc/group
```


-----------------------------------------------------
Create FreeBSD VM using VMWare workstation - https://www.youtube.com/watch?v=1U58YeGEMac