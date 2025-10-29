[oracle@localhost ~]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
-rw-rw----. 1 oracle oinstall     1544 Oct 28 17:54 hc_orcl.dat
-rw-rw----. 1 oracle oinstall     1544 Oct 28 17:58 hc_prod1.dat
-rw-rw----. 1 oracle oinstall     1544 Sep 22 11:56 hc_prod.dat
-rwxrwxr-x. 1 oracle oinstall     3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall     1094 Oct 15 23:51 initorcl.ora
-rw-r-----. 1 oracle oinstall       24 Sep 22 11:59 lkORCL
-rw-r-----. 1 oracle oinstall       24 Oct 28 12:36 lkPROD1
-rw-r-----. 1 oracle oinstall     2048 Sep 22 12:04 orapworcl
-rw-r-----. 1 oracle oinstall     2048 Oct 28 12:42 orapwprod1
[oracle@localhost dbs]$ cp orapwprod1 orapwabhishikkdey
[oracle@localhost dbs]$ ls -ltr
-rw-rw----. 1 oracle oinstall     1544 Oct 28 17:54 hc_orcl.dat
-rw-r-----. 1 oracle oinstall     3584 Oct 28 17:54 spfileorcl.ora
-rw-rw----. 1 oracle oinstall     1544 Oct 28 17:58 hc_prod1.dat
-rw-r-----. 1 oracle oinstall     3584 Oct 28 17:58 spfileprod1.ora
-rw-r-----. 1 oracle oinstall     2048 Oct 28 21:50 orapwabhishikkdey
create password file manually

OPW-00029: Password complexity failed for SYS user : Password must contain at least 8 characters.
[oracle@localhost dbs]$ orapwd file=orapwabhi

Enter password for SYS: 

OPW-00029: Password complexity failed for SYS user : Password must contain at least 1 digit.
[oracle@localhost dbs]$ orapwd file=orapwabhi

Enter password for SYS: 
[oracle@localhost dbs]$ 

[oracle@localhost dbs]$ . oraenv
ORACLE_SID = [orcl] ? prod1
The Oracle base remains unchanged with value /u01/app/oracle
[oracle@localhost dbs]$ adrci

ADRCI: Release 19.0.0.0.0 - Production on Wed Oct 29 10:30:12 2025

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

No ADR base is set
adrci> set base /u01/app/oracle
adrci> show base
ADR base is "/u01/app/oracle"
adrci> show alert

Choose the home from which to view the alert log:

1: diag/rdbms/orcl/orcl
2: diag/rdbms/prod1/prod1
3: diag/clients/user_root/host_61728193_110
Q: to quit

2025-10-28 12:36:17.953000 +05:30
Starting ORACLE instance (normal) (OS id: 8307)
****************************************************
 /dev/shm will be used for creating SGA
Large pages will not be used. Only standard 4K pages will be used
****************************************************
**********************************************************************
Dump of system resources acquired for SHARED GLOBAL AREA (SGA)
 Per process system memlock (soft) limit = 128G
 Expected per process system memlock (soft) limit to lock
 instance MAX SHARED GLOBAL AREA (SGA) into memory: 1040M
 Available system pagesizes:
  4K, 2048K
 Supported system pagesize(s):
  PAGESIZE  AVAILABLE_PAGES  EXPECTED_PAGES  ALLOCATED_PAGES  ERROR(s)
        4K       Configured          266242          266242        NONE
 Reason for not supporting certain system pagesizes:
  2048K - Dynamic allocate and free memory regions
**********************************************************************
2025-10-28 12:36:26.369000 +05:30
LICENSE_MAX_SESSION = 0
LICENSE_SESSIONS_WARNING = 0
Initial number of CPU is 1
Number of processor cores in the system is 1
Number of processor sockets in the system is 1
Shared memory segment for instance monitoring created
