### Time set in linux BIOS BMC All 3 places are covered: BIOS, BMC and Linux.
```date -u '+%Y-%m-%d %H:%M:%S%z' -s '2019-03-05 11:01:42+0000'```
command sets a temporary datetime for Linux.

```hwclock –systohc```
synchronizes the Linux time to the BIOS (RTC).

hwclock is a utility for accessing the hardware clock, also referred to as the Real Time Clock (RTC). The hardware clock is independent of the operating system you use and works even when the machine is shut down. This utility is used for displaying the time from the hardware clock. hwclock also contains facilities for compensating for systematic drift in the hardware clock.

Either you can set the hardware clock to the current system time by using this command:

```hwclock --systohc```

```ipmitool sel time set now```  #synchronizes the Linux time to the BMC.

### 获取系统的启动时间
```
PTY-BASH> uptime
 16:07pm  up 19 days  4:15,  81 users,  load average: 1.69, 1.04, 0.88

```

### 2>&1
```
我们在Linux下经常会碰到nohup command>/dev/null 2>&1 &这样形式的命令。首先我们把这条命令大概分解下首先就是一个nohup表示当前用户和系统的回话下的进城忽略响应HUP消息。&是把该命令以后台的job的形式运行。那么就剩下command>/dev/null 2>&1,command>/dev/null较好理解，/dev/null表示一个空设备，就是说吧command的执行结果重定向到空设备中，说白了就是不显示任何信息。那么2>&1又是什么含义?

2>&1
几个基本符号及其含义
/dev/null 表示空设备文件
0 表示stdin标准输入
1 表示stdout标准输出
2 表示stderr标准错误
从command>/dev/null说起
其实这条命令是一个缩写版，对于一个重定向命令，肯定是a > b这种形式，那么command > /dev/null难道是command充当a的角色，/dev/null充当b的角色。这样看起来比较合理，其实一条命令肯定是充当不了a，肯定是command执行产生的输出来充当a，其实就是标准输出stdout。所以command > /dev/null相当于执行了command 1 > /dev/null。执行command产生了标准输出stdout(用1表示)，重定向到/dev/null的设备文件中。

说说2>&1
通过上面command > /dev/null等价于command 1 > /dev/null,那么对于2>&1也就好理解了，2就是标准错误，1是标准输出，那么这条命令不就是相当于把标准错误重定向到标准输出么。等等是&1而不是1，这里&是什么？这里&相当于等效于标准输出。这里有点不好理解，先看下面。

command>a 2>a 与 command>a 2>&1的区别
通过上面的分析，对于command>a 2>&1这条命令，等价于command 1>a 2>&1可以理解为执行command产生的标准输入重定向到文件a中，标准错误也重定向到文件a中。那么是否就说command 1>a 2>&1等价于command 1>a 2>a呢。其实不是，command 1>a 2>&1与command 1>a 2>a还是有区别的，区别就在于前者只打开一次文件a，后者会打开文件两次，并导致stdout被stderr覆盖。&1的含义就可以理解为用标准输出的引用，引用的就是重定向标准输出产生打开的a。从IO效率上来讲，command 1>a 2>&1比command 1>a 2>a的效率更高。

举个栗子
来个shell

//test.sh
#!/bin/sh
t
date
chmod +x test.sh为test.sh增加执行权限。这里我们弄了两条命令，其中t指令并不存在，执行会报错，会输出到stderr。date能正常执行，执行会输出当前时间，会输出到stdout。

执行./test.sh > res1.log结果为

我们发现stderr并没有被重定向到res1.log中，stderr被打印到了屏幕上。这也进一步证明了上面说的./test.sh > res1.log等价于./test.sh 1>res1.log

执行./test.sh>res2.log 2>&1结果为

这次我们发现stdout和stderr都被重定向到了res2.log中了。上面我们未对stderr也就是2说明如何输出，stderr就输出到了屏 幕上，这里我们不仅对stdout进行说明，重定向到res2.log中，对标准错误也进行了说明，让其重定向到res2.log的引用即 res2.log的文件描述符中。

再思考一下
为何2>&1要写在command>1的后面，直接用2可以么。比如ls 2>a。其实这种用法也是可以的，ls命令列出当前的目录，用stdout（1）表示，由于这个时候没有stderr(2)，这个时候执行ls 2>a也会正常产生一个a的文件，但是a的文件中是空的，因为这时候执行ls并没有产生stderr(2)。
```

```
查看linux版本的三种常用方法
lsb_release -a
cat /etc/redhat-release
uname -r
```
couldn't connect to display "localhost:10.0"
```
In fact, there is 99% that error related to /etc/hosts file

X server just unable to resolve localhost and all consequent actions just fails.

Please be sure that you have a record like

127.0.0.1 localhost
in your /etc/hosts file.
```

make the root can be login from remote
```
sudo vi /etc/ssh/sshd_config
#change to 'PermitRootLogin yes'
sudo service ssh restart
```

install centos mini. can't connect to network. do below step.
```
#修改配置文件
vi /etc/sysconfig/network-scripts/ifcfg-eth0

#找到选项ONBOOT
ONBOOT=YES|NO
#将ONBOOT设置为YES
ONBOOT=YES

#重启
reboot

#如果还不行，在虚拟机中的设置中disable以前的网络，增加新的网络，选择->桥接网卡模式->桥接到可以上网的网卡，并在/etc/sysconfig/network-scripts/中增加相应的配置文件。重启网络

yum install -y openssh git net-tools
```


## CentOS, 安装依赖包
```
yum install yum-utils
repoquery -R --resolve --recursive tpm2-tools | xargs -r yumdownloader
yun install * --skip-broken --setopt=protected_multilib=false
```

### HPET  (High Precision Event Timer)俗称高精度定时器<\br>
https://blog.csdn.net/laoliu_soso/article/details/83712293
```
#include <stdio.h>
#include <stdlib.h;>
#include <fcntl.h>
#include <time.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <signal.h>
#include <fcntl.h>
#include <sys/time.h>
#include <linux/hpet.h>
#include <stdint.h>
#include <sys/ioctl.h>
#include <signal.h>
/*
gcc hpet.c -o hpet
./hpet 64 99
*/

static uint16_t hpet_sigio_count;
static uint64_t secs;

static void
hpet_alarm(int val)
{
   struct timespec t;
   clock_gettime(CLOCK_REALTIME, &t);

   if (!secs)  secs = t.tv_sec;

   fprintf(stderr, "hpet_alarm called. iteration: %2d  secs: %ld  nsecs: %ld \n",
                    hpet_sigio_count, (t.tv_sec - secs) , t.tv_sec * 100000 + t.tv_nsec );

   hpet_sigio_count++;
}

int
main(int argc, const char **argv)
{
    struct sigaction old, new;
    struct hpet_info info;
    int              frequency;
    int              iterations;
    int              retval = 0;
    int              fd;
    int              r, i, value;

    if (argc != 3) {
        fprintf(stderr, "Usage: %s frequency(1-64) iterations(10-99)\n", argv[0]);
        return -1;
    }

    frequency = atoi(argv[1]);
    iterations = atoi(argv[2]);

    if (frequency > 64 || frequency < 1 ) {
        fprintf(stderr, "ERROR: Invalid value for frequency\n");
        return -1;
    }

    if (iterations < 10 || iterations > 99 ) {
        fprintf(stderr, "ERROR: Invalid value for iterations\n");
        return -1;
    }

    hpet_sigio_count = 0;

    sigemptyset(&new.sa_mask);
    new.sa_flags = 0;
    new.sa_handler = hpet_alarm;

    sigaction(SIGIO, NULL, &old);
    sigaction(SIGIO, &new, NULL);

    fd = open("/dev/hpet", O_RDONLY);
    if (fd < 0) {
        fprintf(stderr, "ERROR: Failed to open /dev/hpet\n");
        return -1;
    }

    if ((fcntl(fd, F_SETOWN, getpid()) == 1) ||
        ((value = fcntl(fd, F_GETFL)) == 1) ||
        (fcntl(fd, F_SETFL, value | O_ASYNC) == 1)) {
        fprintf(stderr, "ERROR: fcntl failed\n");
        retval = 1;
        goto fail;
    }

    if (ioctl(fd, HPET_IRQFREQ, frequency) < 0) {
        fprintf(stderr, "ERROR: Could not set /dev/hpet to have a %2dHz timer\n", frequency);
        retval = 2;
        goto fail;
    }

    if (ioctl(fd, HPET_INFO, &info) < 0) {
        fprintf(stderr, "ERROR: failed to get info\n");
        retval = 3;
        goto fail;
    }

    fprintf(stdout, "\nhi_ireqfreq: 0x%lx  hi_flags: %0x%lx  hi_hpet: 0x%x  hi_timer: 0x%x\n\n",
            info.hi_ireqfreq,  info.hi_flags, info.hi_hpet, info.hi_timer);

    r = ioctl(fd, HPET_EPI, 0);
    if (info.hi_flags && (r < 0)) {
        fprintf(stderr, "ERROR:  HPET_EPI failed\n");
        retval = 4;
        goto fail;
    }

    if (ioctl(fd, HPET_IE_ON, 0) < 0) {
        fprintf(stderr, "ERROR: HPET_IE_ON failed\n");
        retval = 5;
        goto fail;
    }

    /* wait for specified number of signal interrupts */
    for (i = 0; i < iterations; i++) {
        (void) pause();
    }

    if (ioctl(fd, HPET_IE_OFF, 0) < 0) {
        fprintf(stderr, "ERROR: HPET_IE_OFF failed\n");
        retval = 6;
    }

fail:
    sigaction(SIGIO, &old, NULL);

    if (fd > 0)
        close(fd);

    return retval;
}

```

Samba Install Config
```
useradd -c "shdyotan" shdyotan
passwd shdyotan  #flex@1234
smbpasswd -a shdyotan #flex@1234

cd /etc/samba/
mkdir -p /data/samba/FTS_share_folder
chmod -R 777 /data/samba/FTS_share_folder
cp smb.conf smb.conf_bak
vi smb.conf

[FTS_share_folder]
        comment = Printer Drivers
        path = /data/samba/FTS_share_folder
        write list = root,shdyotan
        browseable = yes
        writeable = yes
        read only = No
        inherit acls = Yes
        #create mask = 0664
        #directory mask = 0775



systemctl stop firewalld
systemctl disable firewalld


systemctl start smb
systemctl enable smb
	
setenforce 0
```

### 一次性运行多条指令

一次性运行多条指令有很多好处，例如节省时间、加强指令之间的关联、增大同事的维护难度等等。这个技巧在终端命令行和脚本都可以用到，主要有三种体现方式：

#### 1）使用 “;” 符号运行多条指令
使用方式：
```
$ cmd1 ; cmd2 ; cmd3
1
```
首先执行cmd1，然后执行cmd2，最后执行cmd3。
这种是AOE技能，无论你输入多少条指令都还会按顺序一一执行，就算有指令执行失败也会继续执行后面的指令，出手就没有回头，除非你把系统干掉。

#### 2）使用 “&&” 符号运行多条指令
使用方式：
```
$ cmd1 && cmd2 && cmd3
1
```
首先执行cmd1，cmd1执行成功之后才执行cmd2，cmd2执行成功之后再执行cmd3。前一条指令执行失败，则后面的指令都不会执行。
这种关系比较密切，当有个别指令翻车的时候，后面的指令可以立马知道，及时下车，防止连环车祸。

#### 3）使用 “||” 符号运行多条指令
使用方式：
```
$ cmd1 || cmd2 || cmd3
1
```
首先执行cmd1，当cmd1执行失败时执行cmd2，当cmd2失败时执行cmd3。前一条指令执行成功，则后面的指令都不会执行。
