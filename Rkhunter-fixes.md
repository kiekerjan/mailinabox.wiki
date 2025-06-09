New installations of rkhunter are detecting issues, which might be ignored by changing `/etc/rkhunter.conf`

Newer versions of the ssh server include configuration via the `/etc/ssh/sshd_config.d` folder, which rkhunter does not take into account. If you're sure that you've disabled root access (check with `sudo sshd -T | grep permitrootlogin`) you can disable the check in rkhunter with the following configuration line: `ALLOW_SSH_ROOT_USER=unset`

To ignore detection of hidden files, add lines containing:
```
ALLOWHIDDENFILE=/etc/.resolv.conf.systemd-resolved.bak
ALLOWHIDDENFILE=/etc/.updated
```
Multiple lines can be added
