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

The monitor daemon will also maintain two queues: one for uploads and
one for downloads. Two threads will monitor these queues and, when items
are present, will perform the requests upload or download operations. Both
operations will implement callback functions:
* For the upload queue, the entire operation should be asynchronous - that is,
once a file is marked as dirty and queued for upload, control will be
returned to the original client process and they will be able to continue on
their way without waiting for the upload to complete. The upload thread will
take care of uploading the data and will then callback to a function that
will mark the file clean (= remove dirty bit) and de-queue the request.
* For the download queue, the operations can either be synchronous or
asynchronous depending upon how the administrator has configured
operations. In synchronous operation (the default), the client process
that requests opening a file that has been stubbed to the cloud will
have to wait for the download thread of the monitoring daemon to
retrieve the file and put back the contents of the file before
continuing on with the processing. For asynchronous operation, the
client will simply be denied access by the monitoring daemon until the
download thread has completed the transfer, replaced the file contents, and
removed the stub and recall flags from the file.

# offload
The offload process will be responsible for removing the contents
of files from the primary filesystem based on parameters entered by
the administrator, and marking those files as stub files. In reality,
the "offload process" can be as simple as something like a find command:

find /hsm -type f -atime +360 -mtime +360 -ctime +360 -exec setfattr -n user.hsm -v 0x01 {} \; -exec echo > {} \;

However, we might try to do something ever so slightly more sophisticated
than that:
* Check to make sure the file is actually in the cloud
* Verify size or checksum or something between local filesystem and cloud.
* Mark file as a stub via xattr
* Replace file contents with S3 URL to the file

# cloudsm_vfs
The Samba VFS module for CloudSM should be reasonably small/simple, and
really just take care of marking stub files as "offline" for the share.
I'm not entirely sure what this means for file shares, as it seems that
you can still attempt to open these files, but, at the very least, it
puts a visual indicator on the file that it is offline.

Along this same line, it might also be interesting to track the tier of
cloud storage that the file has been moved to (e.g. Standard, Glacier,
etc.), and then mark as offline files that are in, for example, Glacier,
and then veto access to the files via the Samba VFS module rather than
trying to retrieve those.

The other operation of the VFS module will be to replace some of the file
stat information with the information stored in the stat xattr. As mentioned
above, this xattr will be used to store the size of the original file, along
with the atime, ctime, and mtime timestamps for the file. The VFS module can
then read this data and replace the real values that would normally be seen
by the Samba client with the ones from the xattr. This way, for files that
have been stubbed, the size, access, change, and modification times will be
seen as the actual values of the file in the cloud rather than the stub file.

# cloudsm_fsal
While I have not done nearly as much investigation or work on a potential
Ganesha FSAL, it seems like doing something similar to the Samba VFS module
would be useful, particularly in displaying size and timestamps for files
that have been stubbed, and, perhaps, for displaying some visual indicator
that a file has been stubbed. Much work remains to be done on this particular
portion, and, to be honest, it's the lowest item on my priority list.