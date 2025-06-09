New installations of rkhunter might detect issues which will be repeated every day in a mail to root. These issues can be alleviated by changing `/etc/rkhunter.conf`

### Warning: Permitrootlogin has not been set
Newer versions of the ssh server include configuration via the `/etc/ssh/sshd_config.d` folder, which rkhunter does not take into account. If you're sure that you've disabled root access (check with `sudo sshd -T | grep permitrootlogin`) you can disable the check in rkhunter with the following configuration line: `ALLOW_SSH_ROOT_USER=unset`

### Warning: Hidden file found
To ignore detection of hidden files, add lines containing:
```
ALLOWHIDDENFILE=/etc/.resolv.conf.systemd-resolved.bak
ALLOWHIDDENFILE=/etc/.updated
```
Multiple lines can be added
