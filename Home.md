The Oracle base remains unchanged with value /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Wed Oct 15 22:13:28 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1174404432 bytes
Fixed Size		    8895824 bytes
Variable Size		  704643072 bytes
Database Buffers	  452984832 bytes
Redo Buffers		    7880704 bytes
SQL> show parameter spfile;

SQL> show parameter control_files;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
control_files			     string	 /u01/app/oracle/oradata/ORCL/c
						 ontrol01.ctl, /u01/app/oracle/
						 fast_recovery_area/ORCL/contro
						 l02.ctl


NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string	 /u01/app/oracle/product/19.0.0
						 /dbhome_1/dbs/spfileorcl.ora
SQL> 

Database mounted.
Database opened.
SQL> create user abhishikkdey identified by abhishikkdey
  2  ;

User created.

SQL> grant create session to abhishikkdey
  2  ;

Grant succeeded.

SQL> grant select on scott.emp to abhishikkdey
  2  ;

Grant succeeded.


--command to check bg process start.
[oracle@localhost ~]$ ps -ef|grep orcl
oracle    3568     1  0 22:13 ?        00:00:00 ora_pmon_orcl
oracle    3570     1  0 22:13 ?        00:00:00 ora_clmn_orcl
oracle    3572     1  0 22:13 ?        00:00:00 ora_psp0_orcl
oracle    3574     1  1 22:13 ?        00:00:18 ora_vktm_orcl
oracle    3579     1  0 22:13 ?        00:00:00 ora_gen0_orcl
oracle    3581     1  0 22:13 ?        00:00:00 ora_mman_orcl
oracle    3585     1  0 22:13 ?        00:00:00 ora_gen1_orcl
oracle    3588     1  0 22:14 ?        00:00:00 ora_diag_orcl
oracle    3590     1  0 22:14 ?        00:00:00 ora_ofsd_orcl
oracle    3594     1  0 22:14 ?        00:00:00 ora_dbrm_orcl
oracle    3596     1  0 22:14 ?        00:00:01 ora_vkrm_orcl
oracle    3598     1  0 22:14 ?        00:00:00 ora_svcb_orcl
oracle    3600     1  0 22:14 ?        00:00:00 ora_pman_orcl
oracle    3602     1  0 22:14 ?        00:00:00 ora_dia0_orcl
oracle    3604     1  0 22:14 ?        00:00:01 ora_dbw0_orcl
oracle    3607     1  0 22:14 ?        00:00:01 ora_lgwr_orcl
oracle    3609     1  0 22:14 ?        00:00:00 ora_ckpt_orcl
oracle    3611     1  0 22:14 ?        00:00:00 ora_smon_orcl
oracle    3613     1  0 22:14 ?        00:00:00 ora_smco_orcl
oracle    3615     1  0 22:14 ?        00:00:00 ora_reco_orcl
oracle    3617     1  0 22:14 ?        00:00:00 ora_w000_orcl

SQL> --checkpoint to view
SQL> select checkpoint_change# from v$database;

CHECKPOINT_CHANGE#
------------------
	   2155931
SQL> desc v$datafile_header
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 FILE#						    NUMBER
 STATUS 					    VARCHAR2(7)
 ERROR						    VARCHAR2(18)
 FORMAT 					    NUMBER
 RECOVER					    VARCHAR2(3)
 FUZZY						    VARCHAR2(3)
 CREATION_CHANGE#				    NUMBER
 CREATION_TIME					    DATE
 TABLESPACE_NAME				    VARCHAR2(30)
 TS#						    NUMBER
 RFILE# 					    NUMBER
 RESETLOGS_CHANGE#				    NUMBER
 RESETLOGS_TIME 				    DATE
 CHECKPOINT_CHANGE#				    NUMBER
 CHECKPOINT_TIME				    DATE
 CHECKPOINT_COUNT				    NUMBER
 BYTES						    NUMBER
 BLOCKS 					    NUMBER
 NAME						    VARCHAR2(513)
 SPACE_HEADER					    VARCHAR2(40)
 LAST_DEALLOC_CHANGE#				    VARCHAR2(20)
 UNDO_OPT_CURRENT_CHANGE#			    VARCHAR2(40)
 CON_ID 					    NUMBER
 IS_SPARSE					    VARCHAR2(3)
 ENCRYPTED					    VARCHAR2(3)

SQL> alter system checkpoint;

System altered.

SQL> selet * from v$log;
SP2-0734: unknown command beginning "selet * fr..." - rest of line ignored.
SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC
---------- ---------- ---------- ---------- ---------- ---------- ---
STATUS		 FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME     CON_ID
---------------- ------------- --------- ------------ --------- ----------
	 1	    1	       4  209715200	   512		1 YES
INACTIVE	       1969539 22-SEP-25      2012640 22-SEP-25 	 0

	 2	    1	       5  209715200	   512		1 YES
INACTIVE	       2012640 22-SEP-25      2145474 15-OCT-25 	 0

	 3	    1	       6  209715200	   512		1 NO
CURRENT 	       2145474 15-OCT-25   1.8447E+19			 0


SQL> alter system switch logfile;

System altered.

SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC
---------- ---------- ---------- ---------- ---------- ---------- ---
STATUS		 FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME     CON_ID
---------------- ------------- --------- ------------ --------- ----------
	 1	    1	       7  209715200	   512		1 NO
CURRENT 	       2204186 15-OCT-25   1.8447E+19			 0

	 2	    1	       5  209715200	   512		1 YES
INACTIVE	       2012640 22-SEP-25      2145474 15-OCT-25 	 0

	 3	    1	       6  209715200	   512		1 YES
INACTIVE	       2145474 15-OCT-25      2204186 15-OCT-25 	 0

SQL> archive log list;
Database log mode	       Archive Mode
Automatic archival	       Enabled
Archive destination	       USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     5
Next log sequence to archive   7
Current log sequence	       7

SQL> --to check archive log list;
SQL> --to check archive mode
SQL> archive log list;
Database log mode	       Archive Mode
Automatic archival	       Enabled
Archive destination	       USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     5
Next log sequence to archive   7
Current log sequence	       7
SQL> --destination of archive file
SQL> show parameter reco;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
control_file_record_keep_time	     integer	 7
db_recovery_file_dest		     string	 /u01/app/oracle/fast_recovery_
						 area
db_recovery_file_dest_size	     big integer 8256M
db_unrecoverable_scn_tracking	     boolean	 TRUE
recovery_parallelism		     integer	 0
remote_recovery_file_dest	     string
SQL>   cd /u01/app/oracle/fast_recovery_area;
[oracle@localhost ~]$ cd /u01/app/oracle/fast_recovery_area;
[oracle@localhost fast_recovery_area]$ ll
total 0
drwxr-x---. 4 oracle oinstall 62 Sep 22 12:04 ORCL
[oracle@localhost fast_recovery_area]$ cd ORCL/
[oracle@localhost ORCL]$ LL
bash: LL: command not found...
[oracle@localhost ORCL]$ ll
total 10352
drwxr-x---. 5 oracle oinstall       60 Oct 15 08:11 archivelog
-rw-r-----. 1 oracle oinstall 10600448 Oct 15 23:16 control02.ctl
drwxr-x---. 2 oracle oinstall        6 Sep 22 12:04 onlinelog
[oracle@localhost ORCL]$ pwd
/u01/app/oracle/fast_recovery_area/ORCL
[oracle@localhost ORCL]$ cd archivelog
[oracle@localhost archivelog]$ ll
total 0
drwxr-x---. 2 oracle oinstall  6 Sep 22 11:59 2025_09_22
drwxr-x---. 2 oracle oinstall  6 Oct 13 22:06 2025_10_13
drwxr-x---. 2 oracle oinstall 68 Oct 15 22:57 2025_10_15
[oracle@localhost archivelog]$ cd 2025_10_15
[oracle@localhost 2025_10_15]$ cd 2025_10_13
bash: cd: 2025_10_13: No such file or directory
[oracle@localhost 2025_10_15]$ 
SQL> show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string	 /u01/app/oracle/product/19.0.0
						 /dbhome_1/dbs/spfileorcl.ora
SQL> 
[oracle@localhost 2025_10_15]$ cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
[oracle@localhost dbs]$ ll
total 28
-rw-rw----. 1 oracle oinstall 1544 Oct 15 22:14 hc_orcl.dat
-rw-rw----. 1 oracle oinstall 1544 Sep 22 11:56 hc_prod.dat
-rwxrwxr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rw-r--r--. 1 oracle oinstall 1094 Oct 15 09:06 initorcl.ora
-rw-r-----. 1 oracle oinstall   24 Sep 22 11:59 lkORCL
-rw-r-----. 1 oracle oinstall 2048 Sep 22 12:04 orapworcl
-rw-r-----. 1 oracle oinstall 3584 Oct 15 22:16 spfileorcl.ora
SQL> show parameter sga;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
allow_group_access_to_sga	     boolean	 FALSE
lock_sga			     boolean	 FALSE
pre_page_sga			     boolean	 TRUE
sga_max_size			     big integer 1120M
sga_min_size			     big integer 0
sga_target			     big integer 0
unified_audit_sga_queue_size	     integer	 1048576
SQL> 
SQL> create pfile from spfile;

File created.
[oracle@localhost dbs]$ ls -ltr
total 28
-rwxrwxr-x. 1 oracle oinstall 3079 May 14  2015 init.ora
-rw-rw----. 1 oracle oinstall 1544 Sep 22 11:56 hc_prod.dat
-rw-r-----. 1 oracle oinstall   24 Sep 22 11:59 lkORCL
-rw-r-----. 1 oracle oinstall 2048 Sep 22 12:04 orapworcl
-rw-rw----. 1 oracle oinstall 1544 Oct 15 22:14 hc_orcl.dat
-rw-r-----. 1 oracle oinstall 3584 Oct 15 22:16 spfileorcl.ora
-rw-r--r--. 1 oracle oinstall 1094 Oct 15 23:51 initorcl.ora
[oracle@localhost dbs]$ 

[oracle@localhost dbs]$ cat initorcl.ora
orcl.__data_transfer_cache_size=0
orcl.__db_cache_size=318767104
orcl.__inmemory_ext_roarea=0
orcl.__inmemory_ext_rwarea=0
orcl.__java_pool_size=16777216
orcl.__large_pool_size=16777216
orcl.__oracle_base='/u01/app/oracle'#ORACLE_BASE set from environment
orcl.__pga_aggregate_target=503316480
orcl.__sga_target=671088640
orcl.__shared_io_pool_size=33554432
orcl.__shared_pool_size=268435456
orcl.__streams_pool_size=0
orcl.__unified_pga_pool_size=0
*.audit_file_dest='/u01/app/oracle/admin/orcl/adump'
*.audit_trail='db'
*.compatible='19.0.0'
*.control_files='/u01/app/oracle/oradata/ORCL/control01.ctl','/u01/app/oracle/fast_recovery_area/ORCL/control02.ctl'
*.db_block_size=8192
*.db_name='orcl'
*.db_recovery_file_dest='/u01/app/oracle/fast_recovery_area'
*.db_recovery_file_dest_size=8256m
*.diagnostic_dest='/u01/app/oracle'
*.dispatchers='(PROTOCOL=TCP) (SERVICE=orclXDB)'
*.log_archive_format='%t_%s_%r.dbf'
*.memory_target=1106m
*.nls_language='AMERICAN'
*.nls_territory='AMERICA'
*.open_cursors=300
*.processes=350
*.remote_login_passwordfile='EXCLUSIVE'
*.undo_tablespace='UNDOTBS1'
[oracle@localhost dbs]$ 

SQL> show parameter control_file;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
control_file_record_keep_time	     integer	 7
control_files			     string	 /u01/app/oracle/oradata/ORCL/c
						 ontrol01.ctl, /u01/app/oracle/
						 fast_recovery_area/ORCL/contro
						 l02.ctl
SQL> show parameter processes;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
aq_tm_processes 		     integer	 1
db_writer_processes		     integer	 1
gcs_server_processes		     integer	 0
global_txn_processes		     integer	 1
job_queue_processes		     integer	 20
log_archive_max_processes	     integer	 4
processes			     integer	 350
SQL> alter system set processes=300 scope=spfile;
desc v$parameter
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 NUM						    NUMBER
 NAME						    VARCHAR2(80)
 TYPE						    NUMBER
 VALUE						    VARCHAR2(4000)
 DISPLAY_VALUE					    VARCHAR2(4000)
 DEFAULT_VALUE					    VARCHAR2(255)
 ISDEFAULT					    VARCHAR2(9)
 ISSES_MODIFIABLE				    VARCHAR2(5)
 ISSYS_MODIFIABLE				    VARCHAR2(9)
 ISPDB_MODIFIABLE				    VARCHAR2(5)
 ISINSTANCE_MODIFIABLE				    VARCHAR2(5)
 ISMODIFIED					    VARCHAR2(10)
 ISADJUSTED					    VARCHAR2(5)
 ISDEPRECATED					    VARCHAR2(5)
 ISBASIC					    VARCHAR2(5)
 DESCRIPTION					    VARCHAR2(255)
 UPDATE_COMMENT 				    VARCHAR2(255)
 HASH						    NUMBER
 CON_ID 					    NUMBER

select name, ISSYS_MODIFIABLE,ISSES_MODIFIABLE from v$parameter;
NAME			       ISSYS_MOD ISSES
------------------------------ --------- -----
lock_name_space 	       FALSE	 FALSE
processes		       FALSE	 FALSE
sessions		       IMMEDIATE FALSE
timed_statistics	       IMMEDIATE TRUE
timed_os_statistics	       IMMEDIATE TRUE
resource_limit		       IMMEDIATE FALSE
license_max_sessions	       IMMEDIATE FALSE
license_sessions_warning       IMMEDIATE FALSE
long_module_action	       IMMEDIATE FALSE
standby_db_preserve_states     FALSE	 FALSE
instance_abort_delay_time      IMMEDIATE FALSE

NAME			       ISSYS_MOD ISSES
------------------------------ --------- -----
cpu_count		       IMMEDIATE FALSE
cpu_min_count		       IMMEDIATE FALSE
instance_groups 	       FALSE	 FALSE
event			       FALSE	 FALSE

SQL> desc dba_data_files
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 FILE_NAME					    VARCHAR2(513)
 FILE_ID					    NUMBER
 TABLESPACE_NAME				    VARCHAR2(30)
 BYTES						    NUMBER
 BLOCKS 					    NUMBER
 STATUS 					    VARCHAR2(9)
 RELATIVE_FNO					    NUMBER
 AUTOEXTENSIBLE 				    VARCHAR2(3)
 MAXBYTES					    NUMBER
 MAXBLOCKS					    NUMBER
 INCREMENT_BY					    NUMBER
 USER_BYTES					    NUMBER
 USER_BLOCKS					    NUMBER
 ONLINE_STATUS					    VARCHAR2(7)
 LOST_WRITE_PROTECT				    VARCHAR2(7)

select FILE_ID, FILE_NAME, TABLESPACE_NAME from dba_data_files;
FILE_ID FILE_NAME							TABLESPACE_NAME
---------- ------------------------------------------------------------ ------------------------------
	 1 /u01/app/oracle/oradata/ORCL/system01.dbf			SYSTEM
	 3 /u01/app/oracle/oradata/ORCL/sysaux01.dbf			SYSAUX
	 7 /u01/app/oracle/oradata/ORCL/users01.dbf			USERS
	 4 /u01/app/oracle/oradata/ORCL/undotbs01.dbf			UNDOTBS1
SQL> show parameter db_block_size;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
db_block_size			     integer	 8192
SQL> desc dba_extent
SQL> desc dba_extents;
 Name														   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 OWNER															    VARCHAR2(128)
 SEGMENT_NAME														    VARCHAR2(128)
 PARTITION_NAME 													    VARCHAR2(128)
 SEGMENT_TYPE														    VARCHAR2(18)
 TABLESPACE_NAME													    VARCHAR2(30)
 EXTENT_ID														    NUMBER
 FILE_ID														    NUMBER
 BLOCK_ID														    NUMBER
 BYTES															    NUMBER
 BLOCKS 														    NUMBER
 RELATIVE_FNO														    NUMBER

SQL> desc dba_segments;
 Name														   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 OWNER															    VARCHAR2(128)
 SEGMENT_NAME														    VARCHAR2(128)
 PARTITION_NAME 													    VARCHAR2(128)
 SEGMENT_TYPE														    VARCHAR2(18)
 SEGMENT_SUBTYPE													    VARCHAR2(10)
 TABLESPACE_NAME													    VARCHAR2(30)
 HEADER_FILE														    NUMBER
 HEADER_BLOCK														    NUMBER
 BYTES															    NUMBER
 BLOCKS 														    NUMBER
 EXTENTS														    NUMBER
 INITIAL_EXTENT 													    NUMBER
 NEXT_EXTENT														    NUMBER
 MIN_EXTENTS														    NUMBER
 MAX_EXTENTS														    NUMBER
 MAX_SIZE														    NUMBER
 RETENTION														    VARCHAR2(7)
 MINRETENTION														    NUMBER
 PCT_INCREASE														    NUMBER
 FREELISTS														    NUMBER
 FREELIST_GROUPS													    NUMBER
 RELATIVE_FNO														    NUMBER
 BUFFER_POOL														    VARCHAR2(7)
 FLASH_CACHE														    VARCHAR2(7)
 CELL_FLASH_CACHE													    VARCHAR2(7)
 INMEMORY														    VARCHAR2(8)
 INMEMORY_PRIORITY													    VARCHAR2(8)
 INMEMORY_DISTRIBUTE													    VARCHAR2(15)
 INMEMORY_DUPLICATE													    VARCHAR2(13)
 INMEMORY_COMPRESSION													    VARCHAR2(17)
 CELLMEMORY														    VARCHAR2(24)

to display datafiles- desc dba_data_files;
SQL > select file_id, tablespace_name, file_name from dba_data_files;
creation of tablespace
SQL> create tablespace abhishek datafile'/u01/app/oracle/oradata/ORCL/abhishek01.dbf'size 50m autoextend on;
Tablespace created.
SQL> alter tablespace abhishek add datafile'/u01/app/oracle/oradata/ORCL/abhishek02.dbf'size 50m autoextend on;

Tablespace altered.

##########
/u01/app/oracle/oradata/ORCL/abhishek01.dbf
ABHISHEK

##########
/u01/app/oracle/oradata/ORCL/abhishek02.dbf
ABHISHEK
SQL> create bigfile tablespace abhishek_1 datafile'/u01/app/oracle/oradata/ORCL/abhishek_01.dbf' size 100m autoextend on;

Tablespace created.

SQL> select tablespace_name, status, bigfile from dba_tablespaces;

TABLESPACE_NAME      STATUS    BIG
-------------------- --------- ---
SYSTEM		     ONLINE    NO
SYSAUX		     ONLINE    NO
UNDOTBS1	     ONLINE    NO
TEMP		     ONLINE    NO
USERS		     ONLINE    NO
ABHISHEK	     ONLINE    NO
ABHISHEK_1	     ONLINE    YES

SQL> show parameter undo;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
temp_undo_enabled		     boolean	 FALSE
undo_management 		     string	 AUTO
undo_retention			     integer	 900
undo_tablespace 		     string	 UNDOTBS1
SQL> alter system set undo_retention=1800;

System altered.

SQL> show parameter undo;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
temp_undo_enabled		     boolean	 FALSE
undo_management 		     string	 AUTO
undo_retention			     integer	 1800
undo_tablespace 		     string	 UNDOTBS1
SQL> alter system set undo_tablespace=UNDOTBS2 scope=both;
alter system set undo_tablespace=UNDOTBS2 scope=both

SQL> alter system set undo_tablespace=UNDOTBS2 scope=spfile;

System altered.

SQL> show parameter control_files;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
control_files			     string	 /u01/app/oracle/oradata/ORCL/c
						 ontrol01.ctl, /u01/app/oracle/
						 fast_recovery_area/ORCL/contro
						 l02.ctl

[oracle@localhost ~]$ cd /u02
[oracle@localhost u02]$ ll
total 10356
-rw-r-----. 1 oracle oinstall 10600448 Oct 27 13:40 control03.ctl
-rw-r--r--. 1 oracle oinstall     1094 Oct 15 08:55 initorcl.ora
drwxrwxr-x. 2 oracle oinstall        6 Sep 16 23:14 oradata
[oracle@localhost u02]$ pwd
/u02
[oracle@localhost u02]$ 

SQL> alter system set control_files='/u01/app/oracle/oradata/ORCL/control01.ctl',
  2  '/u01/app/oracle/fast_recovery_area/ORCL/control02.ctl',
  3  '/u02/control03.ctl'      
  4  scope=spfile;

SQL> select name from v$controlfile;

NAME
--------------------------------------------------------------------------------
/u01/app/oracle/oradata/ORCL/control01.ctl
/u01/app/oracle/fast_recovery_area/ORCL/control02.ctl
/u02/control03.ctl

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








