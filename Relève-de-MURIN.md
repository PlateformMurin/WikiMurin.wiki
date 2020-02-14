====== Relève de MURIN ======

Le présent article explique comment relever l'application Oracle MURIN du génotypage à partir d'un serveur vide où rien n'existe hormis une instance CentOS 6.x




===== SCÉNARIO #1 : Sur une machine ne contenant que le système d'exploitation + installation vanille 11gR2 11.2.0.4 =====

Dans le cas de figure il est assumé que MURIN est redéployé sur une machine neuve ne contenant que le système d'exploitation et une instance Oracle database 11gR2 Enterprise, voir l'article //« [[installationtechno:Installation d'Oracle Database 11gR2 sur CentOS]] »//. Installer avec :

  * SID : **murin**
  * Global name : **murin.genome.ulaval.ca**

Il est assumé ici que :
  * La FRA soit :  ''/u02/oracle/flash_recovery_area/murin'' 
  * Le propriétaire de tout ce qui est sous ''/u02/oracle'' : ''oracle:oinstall''
  * Les backupsets sont disponibles sous : ''/mnt/bkp1/murin-backup/MURIN''
  * Vous disposez d'une copie du control file correspondant au jour du recouvrement


==== Restauration et recouvrement de la base de données Oracle ====

  * Vérfier que le fichier ''.bash_profile'' contienne les lignes suivantes, sinon les ajouter :

<file bash /home/oracle/.bash_profile>
export ORACLE_SID=murin
export ORAENV_ASK=NO
. /usr/local/bin/oraenv
</file>

  * passer sous le compte Oracle :

<konsole root>**# su - oracle**
</konsole>

  * Lancez SQL*PLUS et faite un ''SHUTDOWN IMMEDIATE'' de l'instance :
<konsole user>**$ sqlplus / as sysdba **
%%SQL*Plus: Release 11.2.0.1.0 Production on Tue Feb 21 14:18:44 2017

Connected to:
Oracle Database 11g Enterprise Edition Release 11.2.0.1.0 - 64bit Production
With the Partitioning, OLAP, Data Mining and Real Application Testing options

%%
**SQL> SHUTDOWN IMMEDIATE;**
%%Database closed.
Database dismounted.%%
</konsole>

  * Exportez le SPFILE en PFILE temporaire :

<konsole>**CREATE PFILE='/tmp/murin_pfile_tmp' FROM SPFILE**
File created.
</konsole>

  * Vérifier ensuite la valeur des paramètres suivants dans le fichiers

^ Paramètre ^ Valeur
| *.control_files | '/u01/app/oracle/oradata/murin/control01.ctl','/u02/oracle/flash_recovery_area/murin/control02.ctl' |
| *.db_recovery_file_dest | '/u02/oracle/flash_recovery_area' |
| *.db_recovery_file_dest_size | 64424509440((Soit 60 Go => 60*1024*1024*1024)) |

  * Opération inverse récrer le SPFILE à partir du CONTROL FILE :

<konsole>**CREATE SPFILE FROM PFILE='/tmp/murin_pfile_tmp'**
File created.
</konsole>

  * Démarrez l'instance Oracle en NOMOUNT :

<konsole>**SQL> STARTUP NOMOUNT;**
%%ORACLE instance started.

Total System Global Area 6680915968 bytes
Fixed Size		    2213936 bytes
Variable Size		 3623880656 bytes
Database Buffers	 3019898880 bytes
Redo Buffers		   34922496 bytes
%%
</konsole>

  * A présent sortez de SQL*PLUS et lancez RMAN :

<konsole>**$ rman TARGET / NOCATALOG**
%%Recovery Manager: Release 11.2.0.1.0 - Production on Thu Feb 23 12:48:29 2017

Copyright (c) 1982, 2009, Oracle and/or its affiliates.  All rights reserved.

connected to target database: MURIN (not mounted)
using target database control file instead of recovery catalog%%
</konsole>

  * Fixer le DBID qui est dans le cas de MURIN **941078378** :

<konsole>**RMAN> SET DBID=941078378**

executing command: SET DBID
</konsole>

  * Restaurer le //control file// venant avec le jeu de sauvegarde aux deux emplacements (i.e. répertoire principal **et** FRA) :

<konsole>**RMAN> RUN { REPLICATE CONTROLFILE FROM '/tmp/control_murin_bin.ctl'; }**
%%
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=212 device type=DISK
replicating control file
input file name=/tmp/control_murin_bin.ctl
output file name=/u01/app/oracle/oradata/murin/control01.ctl
output file name=/u02/oracle/flash_recovery_area/murin/control02.ctl%%
</konsole>

  * Démarrez l'instance en MOUNT :

<konsole>
**RMAN> STARTUP MOUNT;**
%%
database is already started
database mounted%%
</konsole>

<note important>A partir de cet instant l'instance est en mode ARCHIVELOG</note>

  * A présent que le control file est remplacé vous devriez voir la liste du contenu du jeu de sauvegarde qu'il contient :

<konsole>**RMAN> LIST BACKUP SUMMARY;**
%%
List of Backups
===============
Key     TY LV S Device Type Completion Time #Pieces #Copies Compressed Tag
------- -- -- - ----------- --------------- ------- ------- ---------- ---
35190   B  0  A DISK        08-FEB-17       1       1       NO         COMPLET
35191   B  0  A DISK        08-FEB-17       1       1       NO         COMPLET
35193   B  A  A DISK        08-FEB-17       1       1       NO         COMPLET ARCHIVELOG
35195   B  A  A DISK        08-FEB-17       1       1       NO         ARCHIVES AUX 2 HEURES
35197   B  A  A DISK        08-FEB-17       1       1       NO         ARCHIVES AUX 2 HEURES
35199   B  A  A DISK        08-FEB-17       1       1       NO         ARCHIVES AUX 2 HEURES
35201   B  A  A DISK        08-FEB-17       1       1       NO         ARCHIVES AUX 2 HEURES
35203   B  A  A DISK        08-FEB-17       1       1       NO         ARCHIVES AUX 2 HEURES
35205   B  A  A DISK        08-FEB-17       1       1       NO         ARCHIVES AUX 2 HEURES
35207   B  A  A DISK        08-FEB-17       1       1       NO         ARCHIVES AUX 2 HEURES
35209   B  A  A DISK        08-FEB-17       1       1       NO         ARCHIVES AUX 2 HEURES
35211   B  A  A DISK        08-FEB-17       1       1       NO         ARCHIVES AUX 2 HEURES
35213   B  A  A DISK        08-FEB-17       1       1       NO         ARCHIVES AUX 2 HEURES
35215   B  A  A DISK        09-FEB-17       1       1       NO         ARCHIVES AUX 2 HEURES
35217   B  1  A DISK        09-FEB-17       1       1       NO         INCREMENTAL
35218   B  1  A DISK        09-FEB-17       1       1       NO         INCREMENTAL
35220   B  A  A DISK        09-FEB-17       1       1       NO         INCREMENTAL ARCHIVELOG
35222   B  A  A DISK        09-FEB-17       1       1       NO         ARCHIVES AUX 2 HEURES
35224   B  A  A DISK        09-FEB-17       1       1       NO         ARCHIVES AUX 2 HEURES
35226   B  A  A DISK        09-FEB-17       1       1       NO         ARCHIVES AUX 2 HEURES
(...)
%%
</konsole>

  * Faites un CROSSCHECK pour vérifier que tous les //backup pieces// soient présent et accessibles (''found to be 'AVAILABLE' '')

<note important>Ne vous inquiétez pas du ''EXPIRED'' pour ce qui est dans ''/mnt/bkp1/murin-backup/MURIN/autobackup''</note>

<konsole>**RMAN> CROSSCHECK BACKUP;**
%%
Starting implicit crosscheck backup at 21-FEB-17
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=212 device type=DISK
Crosschecked 92 objects
Finished implicit crosscheck backup at 21-FEB-17

Starting implicit crosscheck copy at 21-FEB-17
using channel ORA_DISK_1
Finished implicit crosscheck copy at 21-FEB-17

searching for all files in the recovery area
cataloging files...
no files cataloged

using channel ORA_DISK_1
crosschecked backup piece: found to be 'AVAILABLE'
backup piece handle=/mnt/bkp1/murin-backup/MURIN/backupset/2017_02_08/o1_mf_nnnd0_COMPLET_d9on0dqs_.bkp RECID=35190 STAMP=935377212
crosschecked backup piece: found to be 'AVAILABLE'
backup piece handle=/mnt/bkp1/murin-backup/MURIN/backupset/2017_02_08/o1_mf_nnnd0_COMPLET_d9ongyc9_.bkp RECID=35191 STAMP=935377678
crosschecked backup piece: found to be 'AVAILABLE'
backup piece handle=/mnt/bkp1/murin-backup/MURIN/backupset/2017_02_08/o1_mf_annnn_COMPLET_ARCHIVELOG_d9oq57v5_.bkp RECID=35193 STAMP=935380438
crosschecked backup piece: found to be 'AVAILABLE'
(...)%%
</konsole>

  * Il faut ensuite déterminer le SCN jusqu'auquel le recouvrement se fera, pour ce faire listez tous les //archive logs// pour vous intéresser au dernier //backup piece// **qui ne soit pas une sauvegarde d'un //control file/SPFILE//** (ici ce qui est sous ''BS KEY 35363'') et notez le //Next SCN// du dernier //archive log// (ici 99193199) :

<konsole>**RMAN> LIST BACKUP OF ARCHIVELOG ALL;**
%%(...)
BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
35363   38.97M     DISK        00:00:00     14-FEB-17      
        BP Key: 35363   Status: AVAILABLE  Compressed: NO  Tag: INCREMENTAL ARCHIVELOG
        Piece Name: /mnt/bkp1/murin-backup/MURIN/backupset/2017_02_14/o1_mf_annnn_INCREMENTAL_ARCHIVEL_db57m65g_.bkp

  List of Archived Logs in backup set 35363
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    22546   99188546   14-FEB-17 99190410   14-FEB-17
  1    22547   99190410   14-FEB-17 99193199   14-FEB-17

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
35364   Full    12.48M     DISK        00:00:01     14-FEB-17      
        BP Key: 35364   Status: EXPIRED  Compressed: NO  Tag: TAG20170214T010631
        Piece Name: /mnt/bkp1/murin-backup/MURIN/autobackup/2017_02_14/o1_mf_s_935888791_db57m8kh_.bkp
  SPFILE Included: Modification time: 09-FEB-17
  Control File Included: Ckp SCN: 99193208     Ckp time: 14-FEB-17
(...)%%
</konsole>

   * La restauration des fichiers et le recouvrement de la base de données peuvent commencer ! Coller ceci dans la ligne de commande RMAN (adapatez le SCN!!)

<file text>
RUN {
SET NEWNAME FOR DATAFILE 1 TO '/u01/app/oracle/oradata/murin/system01.dbf';
SET NEWNAME FOR DATAFILE 2 TO '/u01/app/oracle/oradata/murin/sysaux01.dbf';
SET NEWNAME FOR DATAFILE 3 TO '/u01/app/oracle/oradata/murin/undotbs01.dbf';
SET NEWNAME FOR DATAFILE 4 TO '/u01/app/oracle/oradata/murin/users01.dbf';
SET NEWNAME FOR DATAFILE 5 TO '/u01/app/oracle/oradata/murin/cwmlite01.dbf';
SET NEWNAME FOR DATAFILE 6 TO '/u01/app/oracle/oradata/murin/drsys01.dbf';
SET NEWNAME FOR DATAFILE 7 TO '/u01/app/oracle/oradata/murin/example01.dbf';
SET NEWNAME FOR DATAFILE 8 TO '/u01/app/oracle/oradata/murin/indx01.dbf';
SET NEWNAME FOR DATAFILE 9 TO '/u01/app/oracle/oradata/murin/tools_01.dbf';
SET NEWNAME FOR DATAFILE 10 TO '/u01/app/oracle/oradata/murin/tools_02.dbf';
SET NEWNAME FOR DATAFILE 11 TO '/u01/app/oracle/oradata/murin/invivo_data01.dbf';
SET NEWNAME FOR DATAFILE 12 TO '/u01/app/oracle/oradata/murin/invivo_index01.dbf';
SET NEWNAME FOR DATAFILE 13 TO '/u01/app/oracle/oradata/murin/proteo_data01.dbf';
SET NEWNAME FOR DATAFILE 14 TO '/u01/app/oracle/oradata/murin/proteo_index01.dbf';
SET NEWNAME FOR DATAFILE 15 TO '/u01/app/oracle/oradata/murin/sage_data01.dbf';
SET NEWNAME FOR DATAFILE 16 TO '/u01/app/oracle/oradata/murin/sage_index01.dbf';
SET NEWNAME FOR DATAFILE 17 TO '/u01/app/oracle/oradata/murin/seq_data01.dbf';
SET NEWNAME FOR DATAFILE 18 TO '/u01/app/oracle/oradata/murin/seq_index01.dbf';
SET NEWNAME FOR DATAFILE 19 TO '/u01/app/oracle/oradata/murin/insitu_data01.dbf';
SET NEWNAME FOR DATAFILE 20 TO '/u01/app/oracle/oradata/murin/insitu_data02.dbf';
SET NEWNAME FOR DATAFILE 21 TO '/u01/app/oracle/oradata/murin/insitu_data03.dbf';
SET NEWNAME FOR DATAFILE 22 TO '/u01/app/oracle/oradata/murin/insitu_data04.dbf';
SET NEWNAME FOR DATAFILE 23 TO '/u01/app/oracle/oradata/murin/insitu_index01.dbf';
SET NEWNAME FOR DATAFILE 24 TO '/u01/app/oracle/oradata/murin/happier_data01.dbf';
SET NEWNAME FOR DATAFILE 25 TO '/u01/app/oracle/oradata/murin/happier_data02.dbf';
SET NEWNAME FOR DATAFILE 26 TO '/u01/app/oracle/oradata/murin/happier_data03.dbf';
SET NEWNAME FOR DATAFILE 27 TO '/u01/app/oracle/oradata/murin/happier_data04.dbf';
SET NEWNAME FOR DATAFILE 28 TO '/u01/app/oracle/oradata/murin/happier_data05.dbf';
SET NEWNAME FOR DATAFILE 29 TO '/u01/app/oracle/oradata/murin/happier_index01.dbf';
SET NEWNAME FOR DATAFILE 30 TO '/u01/app/oracle/oradata/murin/happier_index02.dbf';
SET NEWNAME FOR DATAFILE 31 TO '/u01/app/oracle/oradata/murin/beta_c_proteo01.dbf';
SET NEWNAME FOR DATAFILE 32 TO '/u01/app/oracle/oradata/murin/beta_c_proteo_index01.dbf';
SET NEWNAME FOR DATAFILE 33 TO '/u01/app/oracle/oradata/murin/beta_arnaud01.dbf';
SET NEWNAME FOR DATAFILE 34 TO '/u01/app/oracle/oradata/murin/beta_arnaud_index01.dbf';
SET NEWNAME FOR DATAFILE 35 TO '/u01/app/oracle/oradata/murin/bpubliques_data01.dbf';
SET NEWNAME FOR DATAFILE 36 TO '/u01/app/oracle/oradata/murin/bpubliques_data02.dbf';
SET NEWNAME FOR DATAFILE 37 TO '/u01/app/oracle/oradata/murin/bpubliques_data03.dbf';
SET NEWNAME FOR DATAFILE 38 TO '/u01/app/oracle/oradata/murin/bpubliques_data04.dbf';
SET NEWNAME FOR DATAFILE 39 TO '/u01/app/oracle/oradata/murin/bpubliques_index01.dbf';
SET NEWNAME FOR DATAFILE 40 TO '/u01/app/oracle/oradata/murin/bpubliques_index02.dbf';
SET NEWNAME FOR DATAFILE 41 TO '/u01/app/oracle/oradata/murin/bpubliques_index03.dbf';
SET NEWNAME FOR DATAFILE 42 TO '/u01/app/oracle/oradata/murin/candidat01.dbf';
SET NEWNAME FOR DATAFILE 43 TO '/u01/app/oracle/oradata/murin/candidat_index01.dbf';
SET NEWNAME FOR DATAFILE 44 TO '/u01/app/oracle/oradata/murin/oem_repository.dbf';
SET NEWNAME FOR DATAFILE 45 TO '/u01/app/oracle/oradata/murin/pub_data01.dbf';
SET NEWNAME FOR DATAFILE 46 TO '/u01/app/oracle/oradata/murin/pub_index01.dbf';
SET NEWNAME FOR DATAFILE 47 TO '/u01/app/oracle/oradata/murin/siteweb_data01.dbf';
SET NEWNAME FOR DATAFILE 48 TO '/u01/app/oracle/oradata/murin/siteweb_index01.dbf';
SET NEWNAME FOR DATAFILE 49 TO '/u01/app/oracle/oradata/murin/scm_cgind.dbf';
SET NEWNAME FOR DATAFILE 50 TO '/u01/app/oracle/oradata/murin/scm_cgtab.dbf';
SET NEWNAME FOR DATAFILE 51 TO '/u01/app/oracle/oradata/murin/scm_depind.dbf';
SET NEWNAME FOR DATAFILE 52 TO '/u01/app/oracle/oradata/murin/scm_deptab.dbf';
SET NEWNAME FOR DATAFILE 53 TO '/u01/app/oracle/oradata/murin/scm_diagind.dbf';
SET NEWNAME FOR DATAFILE 54 TO '/u01/app/oracle/oradata/murin/scm_diagtab.dbf';
SET NEWNAME FOR DATAFILE 55 TO '/u01/app/oracle/oradata/murin/scm_lobdata.dbf';
SET NEWNAME FOR DATAFILE 56 TO '/u01/app/oracle/oradata/murin/scm_rgind.dbf';
SET NEWNAME FOR DATAFILE 57 TO '/u01/app/oracle/oradata/murin/scm_rgtab.dbf';
SET NEWNAME FOR DATAFILE 58 TO '/u01/app/oracle/oradata/murin/scm_smind.dbf';
SET NEWNAME FOR DATAFILE 59 TO '/u01/app/oracle/oradata/murin/scm_smtab.dbf';
SET NEWNAME FOR DATAFILE 60 TO '/u01/app/oracle/oradata/murin/scm_tempind.dbf';
SET NEWNAME FOR DATAFILE 61 TO '/u01/app/oracle/oradata/murin/scm_temptab.dbf';
SET NEWNAME FOR DATAFILE 62 TO '/u01/app/oracle/oradata/murin/scm_versind.dbf';
SET NEWNAME FOR DATAFILE 63 TO '/u01/app/oracle/oradata/murin/scm_verstab.dbf';
SET NEWNAME FOR DATAFILE 64 TO '/u01/app/oracle/oradata/murin/tov_data01.dbf';
SET NEWNAME FOR DATAFILE 65 TO '/u01/app/oracle/oradata/murin/tov_index01.dbf';
SET NEWNAME FOR DATAFILE 66 TO '/u01/app/oracle/oradata/murin/servseq_data01.dbf';
SET NEWNAME FOR DATAFILE 67 TO '/u01/app/oracle/oradata/murin/servseq_data02.dbf';
SET NEWNAME FOR DATAFILE 68 TO '/u01/app/oracle/oradata/murin/servseq_data03.dbf';
SET NEWNAME FOR DATAFILE 69 TO '/u01/app/oracle/oradata/murin/servseq_data04.dbf';
SET NEWNAME FOR DATAFILE 70 TO '/u01/app/oracle/oradata/murin/servseq_data05.dbf';
SET NEWNAME FOR DATAFILE 71 TO '/u01/app/oracle/oradata/murin/servseq_data06.dbf';
SET NEWNAME FOR DATAFILE 72 TO '/u01/app/oracle/oradata/murin/servseq_index01.dbf';
SET NEWNAME FOR DATAFILE 73 TO '/u01/app/oracle/oradata/murin/sentiers_data01.dbf';
SET NEWNAME FOR DATAFILE 74 TO '/u01/app/oracle/oradata/murin/sentiers_index01.dbf';
SET NEWNAME FOR DATAFILE 75 TO '/u01/app/oracle/oradata/murin/quest_data01.dbf';
SET NEWNAME FOR DATAFILE 76 TO '/u01/app/oracle/oradata/murin/quest_index01.dbf';
SET NEWNAME FOR DATAFILE 77 TO '/u01/app/oracle/oradata/murin/chips_data01.dbf';
SET NEWNAME FOR DATAFILE 78 TO '/u01/app/oracle/oradata/murin/betaseq_data01.dbf';
SET NEWNAME FOR DATAFILE 79 TO '/u01/app/oracle/oradata/murin/chips01.dbf';
SET NEWNAME FOR DATAFILE 80 TO '/u01/app/oracle/oradata/murin/beta_chips01.dbf';
SET NEWNAME FOR DATAFILE 81 TO '/u01/app/oracle/oradata/murin/beta_invivo_data.dbf';
SET NEWNAME FOR DATAFILE 82 TO '/u01/app/oracle/oradata/murin/beta_path_data.dbf';
SET NEWNAME FOR DATAFILE 83 TO '/u01/app/oracle/oradata/murin/beta_drs_data.dbf';
SET NEWNAME FOR DATAFILE 84 TO '/u01/app/oracle/oradata/murin/beta_atlas_data.dbf';
SET NEWNAME FOR DATAFILE 85 TO '/u01/app/oracle/oradata/murin/beta_chips_data.dbf';
SET NEWNAME FOR DATAFILE 86 TO '/u01/app/oracle/oradata/murin/chipgff_data.dbf';
SET NEWNAME FOR DATAFILE 87 TO '/u01/app/oracle/oradata/murin/beta_proteo_data.dbf';
SET NEWNAME FOR DATAFILE 88 TO '/u01/app/oracle/oradata/murin/BPUBLIQUES_TEMP_DATA01.dbf';
SET NEWNAME FOR DATAFILE 89 TO '/u01/app/oracle/oradata/murin/servseq_data07.dbf';
SET NEWNAME FOR DATAFILE 90 TO '/u01/app/oracle/oradata/murin/servseq_data08.dbf';
RESTORE DATABASE;
SWITCH DATAFILE ALL;
RECOVER DATABASE UNTIL SCN 99193199;
}
</file>

  * Une fois la restauration finie.... sortir de RMAN et revenir sur SQL*PLUS et changer l'emplacement des on-line redo logs :

<konsole root>**# sqlplus / as sysdba**
**SQL> ALTER DATABASE RENAME FILE '/home/oracle/app/oracle/oradata/murin/redo01.log' TO '/u02/oracle/flash_recovery_area/murin/redo01.log';**
Database altered.
**SQL> ALTER DATABASE RENAME FILE '/home/oracle/app/oracle/oradata/murin/redo02.log' TO '/u02/oracle/flash_recovery_area/murin/redo02.log';**
Database altered.
**SQL> ALTER DATABASE RENAME FILE '/home/oracle/app/oracle/oradata/murin/redo03.log' TO '/u02/oracle/flash_recovery_area/murin/redo03.log';**
Database altered.
</konsole>

  * Retourner dans RMAN et faire :

<konsole root>**RMAN> ALTER DATABASE OPEN RESETLOGS UPGRADE;**
</konsole>

  * Retourner dans SQL*PLUS et faire:

SQL>DROP TABLESPACE REPOS_TEMP  INCLUDING CONTENTS AND DATAFILES;
CREATE TEMPORARY TABLESPACE REPOS_TEMP TEMPFILE '/u01/app/oracle/oradata/murin/scm_reptmp.dbf' SIZE 10M AUTOEXTEND ON MAXSIZE 500M;


CREATE TEMPORARY TABLESPACE TEMP2 TEMPFILE '/u01/app/oracle/oradata/murin/temp02.dbf' SIZE 100m;
ALTER DATABASE DEFAULT TEMPORARY TABLESPACE TEMP2;

!rm /u01/app/oracle/oradata/murin/temp01.dbf
DROP TABLESPACE TEMP INCLUDING CONTENTS AND DATAFILES;
CREATE TEMPORARY TABLESPACE TEMP TEMPFILE '/u01/app/oracle/oradata/murin/temp01.dbf' SIZE 100M AUTOEXTEND ON MAXSIZE 4G;
ALTER DATABASE DEFAULT TEMPORARY TABLESPACE TEMP;

DROP TABLESPACE TEMP2 INCLUDING CONTENTS AND DATAFILES;


Voir page https://girishvk.wordpress.com/2015/05/04/restore-from-older-version-of-database-and-upgrade-at-same-time/

Restart  Phase #:41 Files: 1      Time: 0s
Serial   Phase #:42 Files: 1      Time: 6s
Restart  Phase #:43 Files: 1      Time: 0s
Serial   Phase #:44 Files: 1      Time: 6s
Serial   Phase #:45 Files: 1      Time: 1s
Restart  Phase #:46 Files: 1      Time: 0s
Serial   Phase #:47 Files: 2      Time: 153s
Restart  Phase #:48 Files: 1      Time: 0s
Serial   Phase #:49 Files: 2      Time: 273s
Restart  Phase #:50 Files: 1      Time: 0s
Serial   Phase #:51 Files: 2      Time: 1776s
Restart  Phase #:52 Files: 1      Time: 0s
Serial   Phase #:53 Files: 1      Time: 1s
Serial   Phase #:54 Files: 1 

*** WARNING: ERRORS FOUND DURING UPGRADE ***

Due to errors found during the upgrade process, the post
upgrade actions in catuppst.sql have not been automatically run.

 *** THEREFORE THE DATABASE UPGRADE IS NOT YET COMPLETE ***

 1. Evaluate the errors found in the upgrade logs (*.log) and determine the proper action.
 2. Execute the post upgrade script as described in Chapter 3 of the Database Upgrade Guide.

     Time: 120s
Grand Total Time: 2892s


ENSUITE :

@utlprp.sql 6

puis:

@catuppst.sql

ensuite :

SHUTDOWN
START




select count(*) from dba_objects where status = 'INVALID' and object_type in ('PACKAGE','FUNCTION','PROCEDURE')


==== Restauration  de l'application Web (Oracle WebTier) ====



==== Soutien moral ====

=== ORA-01261: Parameter db_recovery_file_dest destination string cannot be translated lors d'un STARTUP ===

Se produit si le chemin donné pour la FRA n'existe pas lors d'un ''STARTUP'' (même ''NOMOUNT''), ce chemin est dans le SPFILE de l'instance Oracle qu'il faut modifier :

  * Depuis SQL*PLUS => ''CREATE PFILE='/tmp/spfile_murin.ora' FROM SPFILE;' ''
  * Editer ''/tmp/spfile_murin.ora'' et mettre une valeur adéauqte pour ''*.db_recovery_file_dest'' comme  par exemple ''/u02/oracle/recovery_area''
  * Depuis SQL*PLUS refaire le SPFILE => ''CREATE SPFILE FROM PFILE='/tmp/spfile_murin.ora' ''
  * Normalement un ''STARTUP'' ne devrait pas poser de problème




===== Notes et commentaires =====

  * https://docs.oracle.com/cd/B19306_01/backup.102/b14191/rcmrecov.htm#i1008662 voir section « Restore and Recovery of the Database on a New Host »
  * Vous verrez parfois des chemins sous la forme '?/...', le point interrogation correspond au $ORACLE_HOME, idem pour '@' qui correspond au SID de l'instance Oracle database.
  * Il existe une certaine confusion entre ''$ORACLE_BASE'' et ''$ORACLE_HOME'', l'architecture OFA est expliquée ici => [[http://www.dba-oracle.com/t_linux_oracle_organizing_files.htm]] et [[https://docs.oracle.com/cd/B19306_01/server.102/b15658/admin_ora.htm#UNXAR130]]
  * Attention à rétention vs est qui est dans le control file => https://pavandba.com/2011/07/11/how-to-define-rman-retention-policy-time/
  * Bon article sur la FRA => https://tamimdba.wordpress.com/tag/db_recovery_file_dest/
  * https://girishvk.wordpress.com/2015/05/04/restore-from-older-version-of-database-and-upgrade-at-same-time/