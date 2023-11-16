---
layout: post
title:  "filled the drive on thinktank so much for not using prod as dev"
date:   2023-11-04 11:47:29
categories: site
---

So now I need to use some of the free space in the volume to make hd size bigger.

Doing this is a bit complicated and made simple by virtue of the fact is a LVM volume on a Xen hypervisor / VM setup.

vg0 is on the NVME drive in grid, and is where the thinktank lvm currently exists as well.
There is already some free space, as shown by vgdisplay

{% highlight bash %}
➜  ~ sudo vgdisplay vg0
[sudo] password for meleneth:
  --- Volume group ---
  VG Name               vg0
  System ID
  Format                lvm2
  Metadata Areas        1
  Metadata Sequence No  96
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                22
  Open LV               10
  Max PV                0
  Cur PV                1
  Act PV                1
  VG Size               <921.70 GiB
  PE Size               4.00 MiB
  Total PE              235954
  Alloc PE / Size       148352 / 579.50 GiB
  Free  PE / Size       87602 / <342.20 GiB
  VG UUID               7Bc7em-eWCj-0FT5-xA0o-Mok2-xL4I-ya2OYm
{% endhighlight %}

lvs shows the current volumes on vg succinctly

{% highlight bash %}
➜  ~ sudo lvs vg0
  LV                  VG  Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  clu-disk            vg0 -wi-ao----  96.00g
  clu-swap            vg0 -wi-ao----   2.00g
  dumont-disk         vg0 -wi-a-----   8.00g
  dumont-swap         vg0 -wi-a-----   1.00g
  gg.sectorfour-disk  vg0 -wi-a-----  32.00g
  gg.sectorfour-swap  vg0 -wi-ao----   2.00g
  gg.sectorfour2-disk vg0 -wi-ao----  32.00g
  lab.sectorfour-disk vg0 -wi-a-----  16.00g
  lab.sectorfour-swap vg0 -wi-a----- 512.00m
  lightcycles-disk    vg0 -wi-a-----  20.00g
  lightcycles-swap    vg0 -wi-a-----   4.00g
  maverick-disk       vg0 -wi-a-----   8.00g
  mcp-disk            vg0 -wi-a-----   8.00g
  mcp-swap            vg0 -wi-a-----   2.00g
  nexus-disk          vg0 -wi-a-----  64.00g
  nexus-swap          vg0 -wi-a-----   2.00g
  rinzler-disk        vg0 -wi-ao---- 116.00g
  rinzler-swap        vg0 -wi-ao----   2.00g
  thinktank-disk      vg0 -wi-ao---- 128.00g
  thinktank-swap      vg0 -wi-ao----   2.00g
  tyreen-disk         vg0 -wi-ao----  32.00g
  tyreen-swap         vg0 -wi-ao----   2.00g
{% endhighlight %}

Let's double it!

{% highlight bash %}
➜  ~ sudo lvextend -L +128G /dev/vg0/thinktank-disk
  Size of logical volume vg0/thinktank-disk changed from 128.00 GiB (32768 extents) to 256.00 GiB (65536 extents).
  Logical volume vg0/thinktank-disk successfully resized.
{% endhighlight %}

Now to go to the machine itself and resize the FS
(on thinktank, where it sees the volume as / mounted from /dev/xvda2)
{% highlight bash %}
╰─ sudo resize2fs /dev/xvda2
resize2fs 1.47.0 (5-Feb-2023)
Filesystem at /dev/xvda2 is mounted on /; on-line resizing required
old_desc_blocks = 16, new_desc_blocks = 32
The filesystem on /dev/xvda2 is now 67108864 (4k) blocks long.
{% endhighlight %}

Success!

{% highlight bash %}
╰─ df -hT
Filesystem     Type      Size  Used Avail Use% Mounted on
udev           devtmpfs   16G     0   16G   0% /dev
tmpfs          tmpfs     3.2G  948K  3.2G   1% /run
/dev/xvda2     ext4      251G  116G  124G  49% /
tmpfs          tmpfs      16G  1.1M   16G   1% /dev/shm
tmpfs          tmpfs     5.0M     0  5.0M   0% /run/lock
tmpfs          tmpfs     3.2G     0  3.2G   0% /run/user/1000
{% endhighlight %}
