To work with HDFS just providing input and consuming output one can use NFS client that is part of MS Windows 7 Enterprise. The drill is well-documented:  
> sudo service nfs stop  
> sudo service rpcbind stop  
> sudo hadoop portmap \&  
> sudo -u hdfs hadoop nfs3 \&  

In Linux  
> sudo mount -t nfs -o vers=3,proto=tcp,nolock,noacl ecsc00abcdefg.epam.com:/  /mnt/nfs   

In Windows SYSTEM32 run Admin command prompt with   
> mount -o nolock nfs-hadoop-host:/data/user U:    

Note that hadoop does not provide working portmap/nfs3-stop command, hadoop-daemon.sh etc does not work. Just sudo jps and kill -9 them.

However I had 3 issues:  
    1. User/Group ID that NFS supplies are not what Linux host knows. The access is denied with misleading "NFS request timeout". Solution: HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\ClientForNFS\CurrentVersion\Default change binary AnonymousUid and AnonymousGid to 502 / 504 or whatever Linux /etc/passwd has for hdfs / hadoop / your user. (Better way would be to use same LDAP server...)    
    Also, after this change a proper Windows service restart is needed and no, MMC / "Services" / "Restart" isn't a proper one. (Event ID: 16387 - Windows(R) failed a request to initialize the Network File System (NFS) redirector.) Use `nfsadmin client stop`.    
    2. File operations fail and NFS server logs say "Please set dfs.namenode.accesstime.precision configuration parameter." Do set it. Also append.truncate, proxyuser.hdfs.groups/hosts *, as in docs.  
    3. When attempting to copy a file (file manager, copy, Cygwin cp) NFS operation fails saying "Operation not supported" set file size. No solution yet...