Welcome to the Ansible-RHEL8-CIS-Benchmarks wiki!

Update log for benchmark changes

1.1.1.1 Ensure mounting of cramfs filesystems is disabled 

1.1.1.2 - Ensure mounting of freevxfs filesystems is disabled	- Changed to vFAT fileysystems

1.1.1.3 - Ensure mounting of jffs2 filesystems is disabled	- Changed to squashfs filesystems - Was 1.1.1.6

1.1.1.4 - Ensure mounting of hfs filesystems is disabled	- Changed to udf filesystems - Was 1.1.1.7

1.1.1.5 - Ensure mounting of hfsplus filesystems is disabled	- Benchmark does not exist

1.1.1.6 - Ensure mounting of squashfs filesystems is disabled	- Replace 1.1.1.3 with this.

1.1.1.7 - Ensure mounting of udf filesystems is disabled	- Replace 1.1.1.4 with this.

1.1.1.8 - Ensure mounting of FAT filesystems is disabled	- Replace 1.1.1.2 with this.


1.1.2 Ensure /tmp is configured 				- No yml

1.1.3 Ensure nodev option set on /tmp partition

1.1.4 Ensure nosuid option set on /tmp partition		- no yml

1.1.5 Ensure noexec option set on /tmp partition
