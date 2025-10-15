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

