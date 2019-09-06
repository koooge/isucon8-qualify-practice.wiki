Welcome to the isucon8-qualify-practice wiki!

systemdで起動したプロセスのログ

```
$ sudo journalctl -u nginx
```

SELinux off
```
$ getenforce
$ sudo vi /etc/selinux/cnfig
SELINUX=disabled
```