This document describes the overall concept of operations for
CloudSM. It is broken up into five primary components:
* filesystem: An underlying Linux filesystem that is being
monitored and managed as a Hierarchical filesystem.
* monitor: Monitor filesystem actions and synchronize the data
to/from S3.
* offload: Based on specified policies, scan the filesystem
and offload data to S3, replacing the data with a stub file
that simply points to the URL where the file is located.
* cloudsm_vfs: Samba-based VFS module that handles marking
of files that have been tiered off and anything else that
would be of interest to a Samba client in a HSM environment.
* cloudsm_fsal: Ganesha FSAL module that handles NFS-related
tasks interesting to an HSM filesystem.

# filesystem
The central component of this project is the filesystem itself,
where data is primarily stored and accessed. While I hope that
this project will be as filesystem-agnostic as possible, there
are a couple of requirements and some bias in the overall design.

First, filesystem support for extended attributes is a requirement
for the CloudSM project, as CloudSM will use extended attributes to
store various information about the state of files. The following
xattrs are currently planned:
* user.hsm.flags: Stores bits that are flipped for various
indications about the file, including:
** stub (1): The file is a stub and has been moved to the
cloud and removed from primary storage.
** recall (2): The file is a stub but is in the process
of being recalled from the cloud back to primary storage.
** dirty (4): For non-stub files, the file has been
modified and is awaiting synchronization to the cloud.
** lost (8): The file is a stub but the cloud version of
the file cannot be located, so the file is lost.
* user.hsm.stats: Stores various stat information about
a file that has been stubbed to the cloud, allowing things
like the Samba VFS module and the Ganesha FSAL to display the
stats of the original file rather than those of the stub. The current
plan is that this information will be stored in the following format:
/[size in bytes]/[access time ns]/[change time ns]/[modified time ns]/

When the filesystem is initially set up for CloudSM, the monitoring
daemon will be started, and then all of the existing data will be
synchronized to S3. From that point on, any time a file is written
(created, modified, etc.), the monitor daemon will note the event, mark
the dirty bit on the xattr, and queue the file for upload to S3.

# monitor
The job of the monitor is to watch for filesystem actions
and to perform the required tasks based on various filesystem
requests. This uses the Linux fanotify facility to subscribe
to events on a given filesystem, monitor those requests, and
take action on certain events. Events of interest are:
* OPEN: When a file is opened, the monitor daemon will look for
the stub HSM bit and, if present, will request that the file
be retrieved from the Cloud. By default this process will take
place synchronously, which means the user will wait for the
process to retrieve the file from S3 and bring it back to the
local filesystem. An asynchronous option will also be available
that will trigger the download but simply deny the user access
to the file until the recall has been completed. A recall operation
will also mark the recall bit of the user.hsm.flags xattr, and if
other processes or users request the same file, the file will not be
re-queued for download but the user will either wait or receive the
same denied message, depending on the desired behavior.
* MODIFY and/or CLOSE_WRITE: When a file is modified or closed with
writes, the monitor daemon will check for the dirty flag, and, if not
present, will mark the file as dirty. It will also add the file to
the upload queue so that the changes written to the file can be
uploaded automatically to S3.