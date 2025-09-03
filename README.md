<div align="center">
  <p><strong>Designed & Documented by Mertugral</strong></p>
  <p>© 2025 Mertugral. All rights reserved.</p>
  <p><a href="https://github.com/ertugralmert">GitHub</a> | <a href="https://linkedin.com/in/mertertugral">LinkedIn</a></p>
</div>  

# RHEL DataStage Installation for requirements

Kurulum Repository(db2) tier -> Service tier -> Engine(DataStage) tier şeklinde olur.  
/tmp dosyasında en az 2.5GB alan olması gerekiyor.

---

## 32 GB of memory Kontrolü

```bash
expr `grep MemTotal /proc/meminfo | awk '{print $2}'` / 1024000
```

## 8 Core Kontrolü

```bash
grep -c processor /proc/cpuinfo
```

## File creation mask Kontrol

```bash
umask
# yapılmalı:
umask 0022
```

## Maximum number of Allowed Open Files  : 10240

**Kontrol:**

```bash
ulimit -n
```

**Configure (geçici):**

```bash
ulimit -n 10240
```

**Oluşturulması gerekiyor yoksa:**

```
etc/security/limits.d/42-nofile.conf
```

**Maximum number of Allowed Open Files kalıcı ayarlanması**

```
etc/security/limits.d/42-nofile.conf
```

İçerik:

```conf
* soft nofile 10240
* hard nofile 10240
```

## Max User Processes : 10240

**Check:**

```bash
ulimit -u
```

**Configure (geçici):**

```bash
ulimit -u 10240
```

**Max User Processes için oluşturun:**

```
/etc/security/limits.d/44-nproc.conf
```

İçerik:

```conf
* soft nproc 10240
* hard nproc 10240
```

---

## Firewall Ayarları

**Firewall Daemon status**

```bash
systemctl status firewalld
```

**Stop Firewall Daemon**

```bash
systemctl stop firewalld
```

**Remove symlinks to Firewall Daemon and reload all services**

```bash
systemctl disable firewalld
```

**Make it permanently impossible to start the Firewall Daemon service**

```bash
systemctl mask firewalld
```

---

## Message Limitleri

**Kontrol:**

```bash
ipcs -lq
```

Eğer **max size of message (bytes)** `65536` dan küçükse:

```
/etc/sysctl.d/42-message-queue.conf
```

İçerik:

```conf
kernel.msgmax=65536
```

Eğer **default max size of queue (bytes)** `65536` dan küçükse:

```
/etc/sysctl.d/42-message-queue.conf
```

İçerik:

```conf
kernel.msgmnb=65536
```

Her iki yapılandırmadan biri önerilen minimum değerlerden daha azsa, Mesaj Sınırları ayarlarını güncellemek için:

```bash
sysctl -p /etc/sysctl.d/42-message-queue.conf
```

---

## Semaphore Limits

**Kontrol:**

```bash
ipcs -ls
```

Aşağıdaki değerlerden herhangi biri önerilen minimumdan düşük olmamalı:

* The max number of arrays is less than **1024**.
* The max semaphores per array is less than **250**.
* The max semaphores system wide is less than **256000**.
* The max ops per semop call is less than **32**.

Eğer daha düşükse şu dosyaya ekleyin:

```
/etc/sysctl.d/44-semaphore.conf
```

İçerik:

```conf
kernel.sem=250 256000 32 1024
```

Uygulamak için:

```bash
sysctl -p /etc/sysctl.d/44-semaphore.conf
```

---

## Required packages

Aşağıdaki paketler gereklidir:

* libc
* libXp
* libXau
* libXext
* libX11
* libxcb
* libXmu
* nss-softokn-freebl
* bc
* ed
* unzip
* perl
* wget
* less
* net-tools
* ipcs
* sed
* grep
* fgrep

Kurulum:

```bash
yum install -y glibc libXp libXau libXext libX11 libxcb libXmu nss-softokn-freebl bc ed unzip perl wget less net-tools ipcs sed grep fgrep
```

### Required for IBM WebSphere® Application Server Network Deployment

* libXtst
* elfutils

Kurulum:

```bash
yum install -y libXtst elfutils
```

### Required for Db2

* libaio
* libstdc++-devel
* pam.i686

Kurulum:

```bash
yum install -y libaio libstdc++-devel pam.i686
```

---

## Yüklenen Paketlerin Kontrolü

```bash
yum list installed <Package name>
```

---

## SELinux (Secure Linux) Devre Dışı Bırakma

WebSphere® Application Server, SELinux ile uyumlu olmadığından enforce edilmesi durumunda devre dışı bırakılmalıdır.

a) **Durumu kontrol edin** (Disabled, Permissive, Enforcing dönebilir. Not: Permissive de kabul edilebilir.)

```bash
getenforce
```

b) **Geçici olarak devre dışı bırakın** (kurulum süresince):

```bash
setenforce -1
```

c) **Kalıcı olarak devre dışı bırakın**: `/etc/selinux/config` dosyasında `SELINUX=...` satırını aşağıdakiyle değiştirin:

```conf
SELINUX=disabled
```

```
```

<div align="center">
  <p><strong>Designed & Documented by Mertugral</strong></p>
  <p>© 2025 Mertugral. All rights reserved.</p>
  <p><a href="https://github.com/ertugralmert">GitHub</a> | <a href="https://linkedin.com/in/mertertugral">LinkedIn</a></p>
</div>  
