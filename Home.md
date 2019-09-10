## Troubleshooting

The [troubleshooting page](https://github.com/marcone/teslausb/wiki/Troubleshooting#troubleshooting) may help if you're having problems getting things to work.

## General Tips

- You don't need to start over from scratch to update teslausb. It is usually enough to rerun setup by ssh-ing into the Pi, and then:
  ```
  sudo -i
  /root/bin/remountfs_rw
  /root/bin/setup-teslausb selfupdate
  /root/bin/setup-teslausb
  reboot
  ```
- 