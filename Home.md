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

