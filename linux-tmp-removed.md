# Linux自动清除tmp目录下文件

## 常见Linux 发行版 /tmp 清理策略

|  发行版   | 何时删除  | 如何配置 |
|  ----  | ----  | ----  |
| Ubuntu 14.04  | 系统开机引导 | 在 /etc/default/rcS 中指定TMPTIME 参数  |
| Ubuntu 16.10  | 系统开机引导 | 在 /etc/tmpfiles.d/tmp.conf 中指定  |
| RedHat-like RHEL6  | 每日定时 | /etc/cron.daily/tmpwatch  |
| RedHat-like RHEL7  | 每日定时 | /usr/lib/tmpfiles.d/tmp.conf  |
| Gentoo  | / | /etc/conf.d/bootmisc  |