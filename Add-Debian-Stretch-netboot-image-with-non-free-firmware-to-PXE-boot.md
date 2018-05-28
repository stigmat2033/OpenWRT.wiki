1. Preperation
<pre><code>apt-get update
apt-get install pax</code></pre>

2. Download image and add firmware to initrd
<pre><code>#!/bin/bash

rm -rf /tmp/tftp/ || exit 1
mkdir -p /tmp/tftp/image || exit 1
mkdir /tmp/tftp/firmware

cd /tmp/tftp/image
wget http://ftp.nl.debian.org/debian/dists/stretch/main/installer-amd64/current/images/netboot/netboot.tar.gz || exit 1
tar -zxf netboot.tar.gz

cd /tmp/tftp/firmware/
wget https://mirror.yandex.ru/debian/pool/non-free/f/firmware-nonfree/firmware-realtek_20161130-3_all.deb
cd /tmp/tftp/
pax -x sv4cpio -w firmware | gzip -c > /tmp/tftp/image/debian-installer/amd64/firmware.cpio.gz || exit 1
cd /tmp/tftp/image/debian-installer/amd64/
cat initrd.gz firmware.cpio.gz > initrd.new.gz || exit 1</code></pre>

3. Push image to OpenWRT

Create directories first:
<pre><code>ssh user@OpenWRT mkdir -p /srv/tftp/images/debian</code></pre>

Push image:
<pre><code>scp /tmp/tftp/image/debian-installer/amd64/linux user@OpenWRT:/srv/tftp/images/debian
scp /tmp/tftp/image/debian-installer/amd64/initrd.new.gz user@OpenWRT:/srv/tftp/images/debian/initrd.gz</code></pre>

4. Add PXE Menu labels
Change /srv/tftp/pxelinux.cfg/default. Example:
<pre><code>echo "
label Debian Stretch x64
menu label Debian Stretch x64
kernel vesamenu.c32
append pxelinux.cfg/debian.menu" >> /srv/tftp/pxelinux.cfg/default</code></pre>
Add new menu:
<pre><code>echo "menu title Debian Stretch x64

label Return
menu label Return
kernel vesamenu.c32
append pxelinux.cfg/default

label Debian Stretch x64 manual
menu label Debian Stretch x64 manual
kernel images/debian/linux
append initrd=images/debian/initrd.gz" >> /srv/tftp/pxelinux.cfg/debian.menu</code></pre>