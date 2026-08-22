Q. No. 1 mkdir Create a directory named linux_lab in your current location.

Command used - mkdir linux_lab
[oracle@localhost ~]$ cd linux_lab
[oracle@localhost linux_lab]$ pwd
/home/oracle/linux_lab


Q. No. 2 mkdir
Inside linux_lab, create three directories: project, backup, logs.

Command used -  mkdir -p linux_lab/project backup logs
[oracle@localhost linux_lab]$ ls -ltr
total 0
drwxr-xr-x. 2 oracle oinstall  6 Aug 22 14:15 logs
drwxr-xr-x. 5 oracle oinstall 51 Aug 22 16:44 project
-rw-r--r--. 1 oracle oinstall  0 Aug 22 16:56 test.txt
drwxr-xr-x. 2 oracle oinstall 37 Aug 22 17:59 backup
drwxr-xr-x. 3 oracle oinstall 21 Aug 22 18:16 linux_lab



Q. No. 3 mkdir
Inside project, create the following directories: database, scripts, config.

Command used -  mkdir -p project/database scripts config
[oracle@localhost project]$ ls -ltr
total 0
drwxr-xr-x. 2 oracle oinstall  6 Aug 22 14:24 scripts
drwxr-xr-x. 2 oracle oinstall  6 Aug 22 14:24 database
drwxr-xr-x. 2 oracle oinstall  6 Aug 22 14:24 config
drwxr-xr-x. 3 oracle oinstall 22 Aug 22 18:22 project


Q. No. 4 ls
Display the contents of your current directory using ls.

Command used -  ls
backup  linux_lab  logs  project  test.txt


Q. No. 5 ls
Display the contents of linux_lab in long listing format.

Command used -   ls -l
drwxr-xr-x. 2 oracle oinstall 37 Aug 22 17:59 backup
drwxr-xr-x. 3 oracle oinstall 21 Aug 22 18:16 linux_lab
drwxr-xr-x. 2 oracle oinstall  6 Aug 22 14:15 logs
drwxr-xr-x. 5 oracle oinstall 51 Aug 22 16:44 project
-rw-r--r--. 1 oracle oinstall  0 Aug 22 16:56 test.txt



Q. No. 6 ls
Display all files and directories, including hidden files, inside linux_lab

Command used - ls -la
total 12
drwxr-xr-x.   6 oracle oinstall   64 Aug 22 18:18 .
drwxr-xr-x. 124 oracle oinstall 8192 Aug 22 14:11 ..
drwxr-xr-x.   2 oracle oinstall   37 Aug 22 17:59 backup
drwxr-xr-x.   3 oracle oinstall   21 Aug 22 18:16 linux_lab
drwxr-xr-x.   2 oracle oinstall    6 Aug 22 14:15 logs
drwxr-xr-x.   6 oracle oinstall   66 Aug 22 18:22 project



Q. No. 7 ls
Display the contents of linux_lab in long listing format including hidden files.

Command used - ls - ls -ltr
total 0
drwxr-xr-x. 2 oracle oinstall  6 Aug 22 14:15 logs
drwxr-xr-x. 2 oracle oinstall 37 Aug 22 17:59 backup
drwxr-xr-x. 3 oracle oinstall 21 Aug 22 18:16 linux_lab
drwxr-xr-x. 6 oracle oinstall 66 Aug 22 18:22 project
-rw-r--r--. 1 oracle oinstall  0 Aug 22 18:28 test.txt



**********Q. No. 8 cp**********
**********Assume a file named test.txt exists in your current directory. Copy it into the backup directory.**********

**********Command used -  touch test.txt**********
**********[oracle@localhost linux_lab]$ ls -ltr**********
**********total 0**********
**********drwxr-xr-x. 2 oracle oinstall  6 Aug 22 14:15 logs**********
**********drwxr-xr-x. 2 oracle oinstall 37 Aug 22 17:59 backup**********
**********drwxr-xr-x. 3 oracle oinstall 21 Aug 22 18:16 linux_lab**********
**********drwxr-xr-x. 6 oracle oinstall 66 Aug 22 18:22 project**********
**********-rw-r--r--. 1 oracle oinstall  0 Aug 22 18:28 test.txt**********
**********[oracle@localhost linux_lab]$ cd backup**********
**********[oracle@localhost backup]$ cp test.txt .**********
**********cp: ‘test.txt’ and ‘./test.txt’ are the same file**********
**********[oracle@localhost backup]$ ls -ltr**********
**********total 0**********
**********-rw-r--r--. 1 oracle oinstall 0 Aug 22 16:58 test.txt**********
**********-rw-r--r--. 1 oracle oinstall 0 Aug 22 17:59 project**********
**********[oracle@localhost backup]$ ls**********
**********project  test.txt**********



**********Q. No. 17 ps**********
**********Display the processes associated with your current terminal/session.**********

**********Command used -[oracle@localhost ~]$ ps**********
**********PID TTY          TIME CMD**********
**********9417 pts/2    00:00:00 bash**********
**********25392 pts/2    00:00:00 ps**********


**********Q. No. 18 ps**********
**********Display all running processes on the Linux system, including processes belonging to other users.**********

**********Command used -[oracle@localhost ~]$ ps -ef**********
**********UID        PID  PPID  C STIME TTY          TIME CMD**********
**********root         1     0  0 Aug14 ?        00:05:09 /usr/lib/systemd/systemd --switched-root --system --deserialize 22**********
**********root         2     0  0 Aug14 ?        00:00:01 [kthreadd]**********
**********root         3     2  0 Aug14 ?        00:00:00 [rcu_gp]**********
**********root         4     2  0 Aug14 ?        00:00:00 [rcu_par_gp]**********
**********root         6     2  0 Aug14 ?        00:00:00 [kworker/0:0H]**********
**********root         8     2  0 Aug14 ?        00:00:00 [mm_percpu_wq]**********
**********root         9     2  0 Aug14 ?        00:01:47 [ksoftirqd/0]**********
**********root        10     2  0 Aug14 ?        00:09:37 [rcu_sched]**********
**********root        11     2  0 Aug14 ?        00:00:25 [migration/0]**********
**********root        13     2  0 Aug14 ?        00:00:00 [cpuhp/0]**********
**********root        14     2  0 Aug14 ?        00:00:00 [cpuhp/1]**********
**********root        15     2  0 Aug14 ?        00:00:45 [migration/1]**********
**********root        16     2  0 Aug14 ?        00:07:23 [ksoftirqd/1]**********
**********root        18     2  0 Aug14 ?        00:00:00 [kworker/1:0H-kb]**********
**********root        20     2  0 Aug14 ?        00:00:00 [kdevtmpfs]**********
**********root        21     2  0 Aug14 ?        00:00:00 [netns]**********
**********root        22     2  0 Aug14 ?        00:00:40 [kauditd]**********
**********root        23     2  0 Aug14 ?        00:00:00 [khungtaskd]**********
**********root        24     2  0 Aug14 ?        00:00:00 [oom_reaper]**********
**********root        25     2  0 Aug14 ?        00:00:00 [writeback]**********
**********root        26     2  0 Aug14 ?        00:00:00 [kcompactd0]**********
**********root        27     2  0 Aug14 ?        00:00:00 [ksmd]**********
**********root       130     2  0 Aug14 ?        00:00:00 [kintegrityd]**********
**********root       131     2  0 Aug14 ?        00:00:00 [kblockd]**********
**********root       132     2  0 Aug14 ?        00:00:00 [blkcg_punt_bio]**********
**********root       133     2  0 Aug14 ?        00:00:00 [tpm_dev_wq]**********
**********root       134     2  0 Aug14 ?        00:00:00 [md]**********
**********root       135     2  0 Aug14 ?        00:00:00 [edac-poller]**********
**********root       136     2  0 Aug14 ?        00:00:00 [devfreq_wq]**********
**********root       137     2  0 Aug14 ?        00:00:00 [watchdogd]**********
**********root       140     2  0 Aug14 ?        00:00:01 [kswapd0:0]**********
**********root       143     2  0 Aug14 ?        00:00:00 [kthrotld]**********
**********root       144     2  0 Aug14 ?        00:00:00 [acpi_thermal_pm]**********
**********root       145     2  0 Aug14 ?        00:00:00 [kmpath_rdacd]**********
**********root       146     2  0 Aug14 ?        00:00:00 [kaluad]**********
**********root       148     2  0 Aug14 ?        00:00:00 [bcache]**********
**********root       149     2  0 Aug14 ?        00:00:00 [bch_journal]**********
**********root       150     2  0 Aug14 ?        00:00:00 [ipv6_addrconf]**********
**********root       151     2  0 Aug14 ?        00:00:00 [dsa_ordered]**********
**********root       152     2  0 Aug14 ?        00:00:00 [kstrp]**********
**********root       159     2  0 Aug14 ?        00:00:00 [kworker/u5:0]**********
**********root       170     2  0 Aug14 ?        00:00:00 [charger_manager]**********
**********root       386     2  0 Aug14 ?        00:00:00 [ata_sff]**********
**********root       388     2  0 Aug14 ?        00:00:00 [scsi_eh_0]**********
**********root       389     2  0 Aug14 ?        00:00:00 [scsi_tmf_0]**********
**********root       390     2  0 Aug14 ?        00:00:00 [scsi_eh_1]**********
**********root       391     2  0 Aug14 ?        00:00:00 [scsi_tmf_1]**********
**********root       393     2  0 Aug14 ?        00:00:00 [scsi_eh_2]**********
**********root       395     2  0 Aug14 ?        00:00:00 [scsi_tmf_2]**********
**********root       401     2  0 Aug14 ?        00:00:00 [scsi_eh_3]**********
**********root       404     2  0 Aug14 ?        00:00:00 [scsi_tmf_3]**********
**********root       408     2  0 Aug14 ?        00:00:00 [irq/18-vmwgfx]**********
**********root       409     2  0 Aug14 ?        00:00:00 [ttm_swap]**********
**********root       417     2  0 Aug14 ?        00:04:07 [kworker/0:1H-kb]**********
**********root       421     2  0 Aug14 ?        00:07:19 [kworker/1:1H-kb]**********
**********root       512     2  0 Aug14 ?        00:00:00 [kdmflush]**********
**********root       522     2  0 Aug14 ?        00:00:00 [kdmflush]**********
**********root       535     2  0 Aug14 ?        00:00:00 [xfsalloc]**********
**********root       536     2  0 Aug14 ?        00:00:00 [xfs_mru_cache]**********
**********root       537     2  0 Aug14 ?        00:00:00 [xfs-buf/dm-0]**********
**********root       538     2  0 Aug14 ?        00:00:00 [xfs-conv/dm-0]**********
**********root       539     2  0 Aug14 ?        00:00:00 [xfs-cil/dm-0]**********
**********root       540     2  0 Aug14 ?        00:00:00 [xfs-reclaim/dm-]**********
**********root       541     2  0 Aug14 ?        00:00:00 [xfs-eofblocks/d]**********
**********root       542     2  0 Aug14 ?        00:00:00 [xfs-log/dm-0]**********
**********root       543     2  0 Aug14 ?        00:04:53 [xfsaild/dm-0]**********
**********root       634     1  0 Aug14 ?        00:09:31 /usr/lib/systemd/systemd-journald**********
**********root       666     1  0 Aug14 ?        00:00:00 /usr/sbin/lvmetad -f**********
**********root       683     1  0 Aug14 ?        00:00:00 /usr/lib/systemd/systemd-udevd**********
**********root       709     2  0 Aug14 ?        00:00:00 [iprt-VBoxWQueue]**********
**********root       715     2  0 Aug14 ?        00:00:00 [cryptd]**********
**********root       768     2  0 Aug14 ?        00:00:00 [xfs-buf/sda1]**********
**********root       769     2  0 Aug14 ?        00:00:00 [xfs-conv/sda1]**********
**********root       770     2  0 Aug14 ?        00:00:00 [xfs-cil/sda1]**********
**********root       771     2  0 Aug14 ?        00:00:00 [xfs-reclaim/sda]**********
**********root       772     2  0 Aug14 ?        00:00:00 [xfs-eofblocks/s]**********
**********root       777     2  0 Aug14 ?        00:00:00 [xfs-log/sda1]**********
**********root       778     2  0 Aug14 ?        00:00:00 [xfsaild/sda1]**********
**********root       785     2  0 Aug14 ?        00:00:00 [kdmflush]**********
**********root       820     2  0 Aug14 ?        00:00:00 [xfs-buf/dm-2]**********
**********root       821     2  0 Aug14 ?        00:00:00 [xfs-conv/dm-2]**********
**********root       822     2  0 Aug14 ?        00:00:00 [xfs-cil/dm-2]**********
**********root       823     2  0 Aug14 ?        00:00:00 [xfs-reclaim/dm-]**********
**********root       824     2  0 Aug14 ?        00:00:00 [xfs-eofblocks/d]**********
**********root       833     2  0 Aug14 ?        00:00:00 [xfs-log/dm-2]**********
**********root       836     2  0 Aug14 ?        00:00:04 [xfsaild/dm-2]**********
**********root       890     1  0 Aug14 ?        00:02:06 /sbin/auditd**********
**********root       892   890  0 Aug14 ?        00:01:51 /sbin/audispd**********
**********root       895   892  0 Aug14 ?        00:01:20 /usr/sbin/sedispatch**********
**********root       904     2  0 Aug14 ?        00:00:00 [rpciod]**********
**********root       905     2  0 Aug14 ?        00:00:00 [xprtiod]**********
**********libstor+   920     1  0 Aug14 ?        00:00:02 /usr/bin/lsmd -d**********
**********root       921     1  0 Aug14 ?        00:00:36 /usr/sbin/irqbalance --foreground**********
**********rtkit      924     1  0 Aug14 ?        00:00:36 /usr/libexec/rtkit-daemon**********
**********root       926     1  0 Aug14 ?        00:00:05 /usr/libexec/udisks2/udisksd**********
**********rpc        928     1  0 Aug14 ?        00:00:01 /sbin/rpcbind -w**********
**********root       929     1  0 Aug14 ?        00:02:17 /sbin/rngd -f**********
**********root       930     1  0 Aug14 ?        00:00:00 /usr/sbin/smartd -n -q never**********
**********root       932     1  0 Aug14 ?        00:00:21 /usr/lib/systemd/systemd-logind**********
**********root       933     1  0 Aug14 ?        00:00:00 /usr/sbin/alsactl -s -n 19 -c -E ALSA_CONFIG_PATH=/etc/alsa/alsactl.conf --initfile=/lib/alsa/init/00main rdaemon**********
**********root       936     1  0 Aug14 ?        00:01:56 /bin/sh /etc/init.d/init.tfa run >/dev/null 2>&1 </dev/null**********
**********root       946     1  0 Aug14 ?        00:00:01 /usr/sbin/ModemManager**********
**********polkitd    947     1  0 Aug14 ?        00:06:17 /usr/lib/polkit-1/polkitd --no-debug**********
**********avahi      952     1  0 Aug14 ?        00:00:44 avahi-daemon: running [linux-3.local]**********
**********dbus       953     1  0 Aug14 ?        00:00:44 /usr/bin/dbus-daemon --system --address=systemd: --nofork --nopidfile --systemd-activation**********
**********root       955     1  0 Aug14 ?        00:00:00 /usr/sbin/gssproxy -D**********
**********chrony     962     1  0 Aug14 ?        00:00:06 /usr/sbin/chronyd**********
**********avahi      963   952  0 Aug14 ?        00:00:00 avahi-daemon: chroot helper**********
**********root       981     1  0 Aug14 ?        00:00:40 /usr/sbin/NetworkManager --no-daemon**********
**********root       984     1  0 Aug14 ?        00:00:00 /usr/sbin/abrtd -d -s**********
**********root       986     1  0 Aug14 ?        00:00:01 /usr/bin/abrt-watch-log -F BUG: WARNING: at WARNING: CPU: INFO: possible recursive locking detected ernel BUG at list_del corruption list_add**********
**********root       987     1  0 Aug14 ?        00:01:05 /usr/bin/abrt-watch-log -F Backtrace /var/log/Xorg.0.log -- /usr/bin/abrt-dump-xorg -xD**********
**********root       988     1  0 Aug14 ?        00:04:44 /usr/libexec/accounts-daemon**********
**********root      1000     1  0 Aug14 ?        00:00:00 /usr/sbin/mcelog --ignorenodev --daemon --syslog**********
**********root      1018     1  0 Aug14 ?        00:00:25 /bin/bash /usr/sbin/ksmtuned**********
**********root      1165   981  0 Aug14 ?        00:00:00 /sbin/dhclient -d -q -sf /usr/libexec/nm-dhcp-helper -pf /var/run/dhclient-enp0s9.pid -lf /var/lib/NetworkManager/dhclient-ecef2440-650f-4238**********
**********root      1548     1  0 Aug14 ?        00:06:15 /usr/bin/VBoxDRMClient**********
**********root      1551     1  0 Aug14 ?        00:03:49 /usr/sbin/VBoxService --pidfile /var/run/vboxadd-service.sh**********
**********root      1721     1  0 Aug14 ?        00:01:34 /usr/bin/python2 -Es /usr/sbin/tuned -l -P**********
**********root      1724     1  0 Aug14 ?        00:00:00 /sbin/iscsid -f -d2**********
**********root      1725     1  0 Aug14 ?        00:02:39 /usr/sbin/sshd -D**********
**********root      1726     1  0 Aug14 ?        00:00:00 /usr/sbin/cupsd -f**********
**********root      1728     1  0 Aug14 ?        00:04:16 /usr/sbin/rsyslogd -n**********
**********root      1733     2  0 Aug14 ?        00:00:00 [iscsi_eh]**********
**********root      1743     1  0 Aug14 ?        00:00:00 /usr/sbin/libvirtd**********
**********root      1766     1  0 Aug14 ?        00:00:00 /usr/sbin/atd -f**********
**********root      1770     1  0 Aug14 ?        00:00:13 /usr/sbin/crond -n**********
**********root      1773     1  0 Aug14 ?        00:00:00 /usr/sbin/gdm**********
**********root      1774     1  0 Aug14 ?        00:00:00 rhnsd**********
**********root      2013  1773  0 Aug14 tty1     00:16:51 /usr/bin/X :0 -background none -noreset -audit 4 -verbose -auth /run/gdm/auth-for-gdm-Ktxlo1/database -seat seat0 -nolisten tcp vt1**********
**********root      2131     1  0 Aug14 ?        00:00:07 /usr/libexec/postfix/master -w**********
**********postfix   2163  2131  0 Aug14 ?        00:00:01 qmgr -l -t unix -u**********
**********root      2178     1  0 Aug14 ?        00:37:39 /u01/app/oracle/tfa/localhost/tfa_home/jre/bin/java -Xms128m -Xmx512m oracle.rat.tfa.TFAMain /u01/app/oracle/tfa/localhost/tfa_home**********
**********nobody    2252     1  0 Aug14 ?        00:00:02 /usr/sbin/dnsmasq --conf-file=/var/lib/libvirt/dnsmasq/default.conf --leasefile-ro --dhcp-script=/usr/libexec/libvirt_leaseshelper**********
**********root      2254  2252  0 Aug14 ?        00:00:00 /usr/sbin/dnsmasq --conf-file=/var/lib/libvirt/dnsmasq/default.conf --leasefile-ro --dhcp-script=/usr/libexec/libvirt_leaseshelper**********
**********root      2583     1  0 Aug14 ?        00:00:01 /usr/libexec/upowerd**********
**********root      2711     1  0 Aug14 ?        00:00:01 /usr/libexec/boltd**********
**********root      2720     1  0 Aug14 ?        00:00:15 /usr/libexec/packagekitd**********
**********root      2726     1  0 Aug14 ?        00:00:03 /usr/sbin/wpa_supplicant -u -f /var/log/wpa_supplicant.log -c /etc/wpa_supplicant/wpa_supplicant.conf -P /var/run/wpa_supplicant.pid**********
**********colord    2805     1  0 Aug14 ?        00:00:00 /usr/libexec/colord**********
**********root      2807     1  0 Aug14 ?        00:04:04 /usr/sbin/pcscd --foreground --auto-exit**********
**********oracle    2862     1  0 Aug17 ?        00:00:00 /usr/libexec/gvfsd-metadata**********
**********root      2921  1773  0 Aug14 ?        00:00:01 gdm-session-worker [pam/gdm-password]**********
**********oracle    2969     1  0 Aug14 ?        00:00:00 /usr/bin/gnome-keyring-daemon --daemonize --login**********
**********oracle    2983  2921  0 Aug14 ?        00:00:03 /usr/libexec/gnome-session-binary --session gnome-classic**********
**********oracle    2992     1  0 Aug14 ?        00:00:00 dbus-launch --sh-syntax --exit-with-session**********
**********oracle    2993     1  0 Aug14 ?        00:00:01 /usr/bin/dbus-daemon --fork --print-pid 5 --print-address 7 --session**********
**********oracle    3023     1  0 Aug14 ?        00:00:00 /usr/libexec/imsettings-daemon**********
**********oracle    3027     1  0 Aug14 ?        00:00:00 /usr/libexec/gvfsd**********
**********oracle    3107     1  0 Aug14 ?        00:00:00 /usr/bin/VBoxClient --clipboard**********
**********oracle    3114  3107  0 Aug14 ?        00:00:00 /usr/bin/VBoxClient --clipboard**********
**********oracle    3122     1  0 Aug14 ?        00:00:00 /usr/bin/VBoxClient --seamless**********
**********oracle    3124  3122  0 Aug14 ?        00:11:29 /usr/bin/VBoxClient --seamless**********
**********oracle    3127     1  0 Aug14 ?        00:00:00 /usr/bin/VBoxClient --draganddrop**********
**********oracle    3128  3127  0 Aug14 ?        00:24:31 /usr/bin/VBoxClient --draganddrop**********
**********oracle    3139     1  0 Aug14 ?        00:00:00 /usr/bin/VBoxClient --vmsvga-session**********
**********oracle    3140  3139  0 Aug14 ?        00:02:37 /usr/bin/VBoxClient --vmsvga-session**********
**********oracle    3151  2983  0 Aug14 ?        00:00:03 /usr/bin/ssh-agent /bin/sh -c exec -l /bin/bash -c "env GNOME_SHELL_SESSION_MODE=classic gnome-session --session gnome-classic"**********
**********oracle    3179     1  0 Aug14 ?        00:00:00 /usr/libexec/at-spi-bus-launcher**********
**********oracle    3184  3179  0 Aug14 ?        00:00:00 /usr/bin/dbus-daemon --config-file=/usr/share/defaults/at-spi2/accessibility.conf --nofork --print-address 3**********
**********oracle    3187     1  0 Aug14 ?        00:00:57 /usr/libexec/at-spi2-registryd --use-gnome-session**********
**********oracle    3218  2983  0 Aug14 ?        00:12:19 /usr/bin/gnome-shell**********
**********oracle    3230     1  0 Aug14 ?        00:00:03 /usr/bin/pulseaudio --start --log-target=syslog**********
**********oracle    3257  3218  0 Aug14 ?        00:00:10 ibus-daemon --xim --panel disable**********
**********oracle    3261  3257  0 Aug14 ?        00:00:00 /usr/libexec/ibus-dconf**********
**********oracle    3265     1  0 Aug14 ?        00:00:00 /usr/libexec/ibus-x11 --kill-daemon**********
**********oracle    3268     1  0 Aug14 ?        00:00:00 /usr/libexec/ibus-portal**********
**********oracle    3278     1  0 Aug14 ?        00:00:00 /usr/libexec/xdg-permission-store**********
**********oracle    3282     1  0 Aug14 ?        00:00:00 /usr/libexec/gnome-shell-calendar-server**********
**********geoclue   3286     1  0 Aug14 ?        00:00:03 /usr/libexec/geoclue -t 5**********
**********oracle    3293     1  0 Aug14 ?        00:00:00 /usr/libexec/dconf-service**********
**********oracle    3304     1  0 Aug14 ?        00:00:00 /usr/libexec/evolution-source-registry**********
**********oracle    3306     1  0 Aug14 ?        00:00:02 /usr/libexec/mission-control-5**********
**********oracle    3316     1  0 Aug14 ?        00:00:10 /usr/libexec/gvfs-udisks2-volume-monitor**********
**********oracle    3317     1  0 Aug14 ?        00:00:00 /usr/libexec/goa-daemon**********
**********oracle    3329     1  0 Aug14 ?        00:00:00 /usr/libexec/gvfs-afc-volume-monitor**********
**********oracle    3335     1  0 Aug14 ?        00:00:00 /usr/libexec/gvfs-gphoto2-volume-monitor**********
**********oracle    3350     1  0 Aug14 ?        00:00:34 /usr/libexec/goa-identity-service**********
**********oracle    3362     1  0 Aug14 ?        00:00:00 /usr/libexec/gvfs-mtp-volume-monitor**********
**********oracle    3381     1  0 Aug14 ?        00:00:00 /usr/libexec/gvfs-goa-volume-monitor**********
**********oracle    3404  2983  0 Aug14 ?        00:00:03 /usr/libexec/gsd-power**********
**********oracle    3405  2983  0 Aug14 ?        00:00:00 /usr/libexec/gsd-print-notifications**********
**********oracle    3408  2983  0 Aug14 ?        00:00:00 /usr/libexec/gsd-rfkill**********
**********oracle    3413  2983  0 Aug14 ?        00:00:00 /usr/libexec/gsd-screensaver-proxy**********
**********oracle    3415  2983  0 Aug14 ?        00:00:00 /usr/libexec/gsd-sharing**********
**********oracle    3418  2983  0 Aug14 ?        00:00:00 /usr/libexec/gsd-account**********
**********oracle    3424  2983  0 Aug14 ?        00:00:00 /usr/libexec/gsd-sound**********
**********oracle    3426  2983  0 Aug14 ?        00:00:00 /usr/libexec/gsd-xsettings**********
**********oracle    3430  2983  0 Aug14 ?        00:00:00 /usr/libexec/gsd-wacom**********
**********oracle    3434  2983  0 Aug14 ?        00:04:10 /usr/libexec/gsd-smartcard**********
**********oracle    3447  2983  0 Aug14 ?        00:00:00 /usr/libexec/gsd-clipboard**********
**********oracle    3448  2983  0 Aug14 ?        00:00:00 /usr/libexec/gsd-a11y-settings**********
**********oracle    3450  2983  0 Aug14 ?        00:00:00 /usr/libexec/gsd-datetime**********
**********oracle    3452  2983  0 Aug14 ?        00:05:54 /usr/libexec/gsd-color**********
**********oracle    3455  2983  0 Aug14 ?        00:00:00 /usr/libexec/gsd-keyboard**********
**********oracle    3457  2983  0 Aug14 ?        00:00:28 /usr/libexec/gsd-housekeeping**********
**********oracle    3459  2983  0 Aug14 ?        00:00:00 /usr/libexec/gsd-mouse**********
**********oracle    3462  2983  0 Aug14 ?        00:00:02 /usr/libexec/gsd-media-keys**********
**********oracle    3486     1  0 Aug14 ?        00:00:00 /usr/libexec/gsd-printer**********
**********oracle    3530  2983  0 Aug14 ?        00:01:30 nautilus-desktop --force**********
**********oracle    3538     1  0 Aug14 ?        00:00:00 /usr/libexec/evolution-calendar-factory**********
**********oracle    3549  3027  0 Aug14 ?        00:00:01 /usr/libexec/gvfsd-trash --spawner :1.4 /org/gtk/gvfs/exec_spaw/0**********
**********oracle    3572  3538  0 Aug14 ?        00:00:00 /usr/libexec/evolution-calendar-factory-subprocess --factory all --bus-name org.gnome.evolution.dataserver.Subprocess.Backend.Calendarx3538x2**********
**********oracle    3609  2983  0 Aug14 ?        00:00:00 /usr/bin/seapplet**********
**********oracle    3618     1  0 Aug14 ?        00:00:00 /usr/libexec/evolution-addressbook-factory**********
**********oracle    3619  2983  0 Aug14 ?        00:00:00 /usr/libexec/tracker-miner-user-guides**********
**********oracle    3626  3257  0 Aug14 ?        00:00:00 /usr/libexec/ibus-engine-simple**********
**********oracle    3632  2983  0 Aug14 ?        00:00:00 /usr/libexec/tracker-miner-apps**********
**********oracle    3637  2983  0 Aug14 ?        00:00:00 /usr/libexec/tracker-miner-fs**********
**********oracle    3645  2983  0 Aug14 ?        00:00:34 /usr/bin/gnome-software --gapplication-service**********
**********oracle    3669  2983  0 Aug14 ?        00:00:00 /usr/libexec/tracker-extract**********
**********oracle    3675  3618  0 Aug14 ?        00:00:00 /usr/libexec/evolution-addressbook-factory-subprocess --factory all --bus-name org.gnome.evolution.dataserver.Subprocess.Backend.AddressBookx**********
**********oracle    3699  2983  0 Aug14 ?        00:00:00 abrt-applet**********
**********oracle    3723     1  0 Aug14 ?        00:04:07 ./escd --key_Inserted="/usr/bin/esc" --on_Signal="/usr/bin/esc"**********
**********oracle    3725  2983  0 Aug14 ?        00:00:00 /usr/libexec/gsd-disk-utility-notify**********
**********oracle    3755     1  0 Aug14 ?        00:00:00 /usr/libexec/tracker-store**********
**********root      3843     1  0 Aug14 ?        00:00:26 /usr/libexec/fwupd/fwupd**********
**********oracle    3848  3027  0 Aug14 ?        00:00:00 /usr/libexec/gvfsd-burn --spawner :1.4 /org/gtk/gvfs/exec_spaw/1**********
**********oracle    3869     1  0 Aug14 ?        00:00:02 /usr/libexec/gnome-terminal-server**********
**********oracle    3877  3869  0 Aug14 ?        00:00:00 gnome-pty-helper**********
**********oracle    3878  3869  0 Aug14 pts/0    00:00:00 bash**********
**********oracle    4054  3878  0 Aug14 pts/0    00:00:31 sqlplus   as sysdba**********
**********root      9301  1725  0 18:08 ?        00:00:00 sshd: oracle [priv]**********
**********oracle    9416  9301  0 18:09 ?        00:00:04 sshd: oracle@pts/2**********
**********oracle    9417  9416  0 18:09 pts/2    00:00:00 -bash**********
**********oracle   10037  3869  0 13:31 pts/1    00:00:00 bash**********
**********oracle   10153 10037  0 13:31 pts/1    00:00:02 sqlplus   as sysdba**********
**********postfix  19914  2131  0 18:57 ?        00:00:00 pickup -l -t unix -u**********
**********root     20528     2  0 19:00 ?        00:00:00 [kworker/0:1-eve]**********
**********root     20757     2  0 19:01 ?        00:00:01 [kworker/1:3-eve]**********
**********root     22699     2  0 19:10 ?        00:00:00 [kworker/u4:0-ev]**********
**********root     22703     2  0 19:10 ?        00:00:01 [kworker/0:2-eve]**********
**********root     23273     2  0 19:13 ?        00:00:00 [kworker/1:2-eve]**********
**********root     24313     2  0 19:17 ?        00:00:00 [kworker/u4:1-ev]**********
**********root     24379     2  0 19:18 ?        00:00:00 [kworker/1:1-ata]**********
**********root     24860     2  0 19:20 ?        00:00:00 [kworker/0:0-eve]**********
**********root     25456   936  0 19:23 ?        00:00:00 /bin/sleep 30**********
**********root     25494  1018  0 19:23 ?        00:00:00 sleep 60**********
**********root     25524  1725  2 19:23 ?        00:00:00 sshd: [accepted]**********
**********sshd     25525 25524  1 19:23 ?        00:00:00 sshd: [net]**********
**********oracle   25526  9417  0 19:23 pts/2    00:00:00 ps -ef**********




**********Q. No. 19 top**********
**********Run the top command and identify any one running process. Record: PID, CPU utilization, and memory utilization.**********

**********Command used - [oracle@localhost ~]$ top**********
**********top - 19:24:07 up 8 days,  3:36,  4 users,  load average: 0.16, 0.17, 0.16**********
**********Tasks: 243 total,   2 running, 172 sleeping,   0 stopped,   0 zombie**********
**********%Cpu(s):  1.6 us,  2.3 sy,  0.0 ni, 94.9 id,  0.0 wa,  0.0 hi,  1.2 si,  0.0 st**********
**********KiB Mem :  9734596 total,  2158244 free,  1179928 used,  6396424 buff/cache**********
**********KiB Swap:  4587516 total,  4586480 free,     1036 used.  7940064 avail Mem**********

**********PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND**********
**********25745 root      20   0  112908   7784   6756 S   1.3  0.1   0:00.04 sshd**********
**********16 root      20   0       0      0      0 S   1.0  0.0   7:23.54 ksoftirqd/1**********
**********3128 oracle    20   0  346468   3132   2812 S   1.0  0.0  24:31.52 VBoxClient**********
**********936 root      20   0  117400   3496   2776 S   0.7  0.0   1:56.10 init.tfa**********
**********2013 root      20   0  351248  74556  43752 S   0.7  0.8  16:52.04 X**********
**********2178 root      20   0 2947564 276040  16140 S   0.7  2.8  37:40.46 java**********
**********25743 oracle    20   0  163716   4656   3804 R   0.7  0.0   0:00.04 top**********
**********9 root      20   0       0      0      0 S   0.3  0.0   1:47.74 ksoftirqd/0**********
**********22 root      20   0       0      0      0 S   0.3  0.0   0:40.65 kauditd**********
**********543 root      20   0       0      0      0 S   0.3  0.0   4:54.04 xfsaild/dm-0**********
**********634 root      20   0   40552   6408   5668 S   0.3  0.1   9:31.81 systemd-journal**********
**********1548 root      20   0  397092    820    704 S   0.3  0.0   6:15.44 VBoxDRMClient**********
**********1551 root      20   0  440032   3668   3216 S   0.3  0.0   3:49.53 VBoxService**********
**********1725 root      20   0  112908   7756   6732 S   0.3  0.1   2:39.65 sshd**********
**********1728 root      20   0  565732  17492  14692 S   0.3  0.2   4:17.01 rsyslogd**********
**********2807 root      20   0  262776   3068   2596 S   0.3  0.0   4:04.65 pcscd**********
**********3124 oracle    20   0  345952   3224   2836 S   0.3  0.0  11:29.75 VBoxClient**********
**********3140 oracle    20   0  350004   3200   2852 S   0.3  0.0   2:37.76 VBoxClient**********
**********3218 oracle    20   0 3536944 294684 104924 S   0.3  3.0  12:19.26 gnome-shell**********
**********3350 oracle    20   0  535316  13556  11668 S   0.3  0.1   0:34.42 goa-identity-se**********
**********3434 oracle    20   0  564344  10988   9812 S   0.3  0.1   4:11.02 gsd-smartcard**********
**********3530 oracle    20   0 1024688  38812  28416 S   0.3  0.4   1:30.52 nautilus-deskto**********
**********3723 oracle    20   0  151616   7124   6244 S   0.3  0.1   4:07.25 escd**********
**********20757 root      20   0       0      0      0 I   0.3  0.0   0:01.36 kworker/1:3-eve**********
**********24860 root      20   0       0      0      0 I   0.3  0.0   0:00.48 kworker/0:0-eve**********
**********25730 root      20   0  160876   8876   7556 S   0.3  0.1   0:00.07 sshd**********
**********25761 sshd      20   0  117248   5484   4428 S   0.3  0.1   0:00.01 sshd**********
**********1 root      20   0  225188  10372   7024 S   0.0  0.1   5:09.60 systemd**********
**********2 root      20   0       0      0      0 S   0.0  0.0   0:01.48 kthreadd**********
**********3 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 rcu_gp**********
**********4 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 rcu_par_gp**********
**********6 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 kworker/0:0H**********
**********8 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 mm_percpu_wq**********
**********10 root      20   0       0      0      0 R   0.0  0.0   9:37.26 rcu_sched**********
**********11 root      rt   0       0      0      0 S   0.0  0.0   0:25.19 migration/0**********
**********13 root      20   0       0      0      0 S   0.0  0.0   0:00.00 cpuhp/0**********
**********14 root      20   0       0      0      0 S   0.0  0.0   0:00.00 cpuhp/1**********
**********15 root      rt   0       0      0      0 S   0.0  0.0   0:45.38 migration/1**********
**********18 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 kworker/1:0H-kb**********
**********20 root      20   0       0      0      0 S   0.0  0.0   0:00.00 kdevtmpfs**********
**********21 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 netns**********
**********23 root      20   0       0      0      0 S   0.0  0.0   0:00.76 khungtaskd**********
**********24 root      20   0       0      0      0 S   0.0  0.0   0:00.00 oom_reaper**********
**********25 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 writeback**********
**********26 root      20   0       0      0      0 S   0.0  0.0   0:00.39 kcompactd0**********
**********27 root      25   5       0      0      0 S   0.0  0.0   0:00.00 ksmd**********
**********130 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 kintegrityd**********
**********131 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 kblockd**********
**********132 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 blkcg_punt_bio**********
**********133 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 tpm_dev_wq**********
**********134 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 md**********
**********135 root       0 -20       0      0      0 I   0.0  0.0   0:00.00 edac-poller**********



**********Q. No. 20 top + ps**********
**********Use top and ps to identify one running process and answer: a. PID b. User c. CPU% d. Memory%.**********

**********Command used -  top + ps**********

**********a. PID - 2178      b. User - root   **********

**********c.CPU% - 0.7       d. Memory%. - 2.8# **********




