===== Migration de MURIN en Oracle 12c ======

<note>Document à caractère historique.</note>
<note warning>Oracle donne une lience d'uilisation d'Oracle HTTP Server avec Oracle Database à l'unique condition qu'Oracle Database et OHS soient tous deux soient dans le __**même**__ environnement</note>

Le présent document explique comment réinstaller Murin sous un environnement Oracle 12c / CentOS 6.x vanille à partir de sauvegardes RMAN prises dans un environnement 11gR2 (11.2.0.3.0). 

Pour des questions 

===== Paramètres pour la base de données Oracle =====

Il est assumé ici que :
  * SID de la base de données : **murin**
  * Global name de la base de données : **murin.genome.ulaval.ca**

Pour les chemins :

  * Emplacement de la Flash/Fast Recovery Area soit :  ''/u02/oracle/recovery_area/MURIN'' 
  * Le propriétaire de tout ce qui est sous ''/u02/oracle'' : ''oracle:oinstall''
  * Les backupsets sont disponibles sous : ''/mnt/bkp1/murin-backup/MURIN'' => Mettre dans ce répertoire le contenu de ''/is2/genotypage/sauvegardes-sequences/sauvegardes-oracle/sauvegardes-oracle/<date du jour de la sauvegarde>/mnt/bkp2/murin-backup/MURIN''
  * Vous disposez d'une copie du control file correspondant au jour du recouvrement, ce fichier est à l'origine sur ''/is2/genotypage/sauvegardes-sequences/sauvegardes-oracle/<date de la sauvegarde>/mnt/bkp2/control-redoLOGS/control_murin_bin.ctl'' 

===== Installation de la base de données Oracle 12c =====

Installer Oracle 12c en suivant la procédure générique « ... » aux nuances suivantes :

  * Pour le type d'installation choisir « //Advanced// » (permet de spécifier quelques paramètres supplémentaires dont le chemin de la FRA).
  * Opter pour la version « Enterprise »
  * Activer le « Database recovery » et mettre le chemin de la FRA tel que mentioné ci-avant
  * **Créer la base de donnée comme une instance simple donc « //non-mutitenant// »**

Une fois la procédure d'installation terminée, vous devriez avoir un //listener// qui est en écoute sur le port TCP/1521 et qui indique ''READY'' (et bien évidemment une base de données qui roule...)

<konsole>**$ lsnrctl status**
%%LSNRCTL for Linux: Version 12.2.0.1.0 - Production on 20-MAR-2017 10:43:25

Copyright (c) 1991, 2016, Oracle.  All rights reserved.

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=ls44.genome.ulaval.ca)(PORT=1521)))
STATUS of the LISTENER
------------------------
Alias                     LISTENER
Version                   TNSLSNR for Linux: Version 12.2.0.1.0 - Production
Start Date                17-MAR-2017 13:15:28
Uptime                    0 days 0 hr. 5 min. 58 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Listener Parameter File   /u01/app/oracle/product/12.2.0/dbhome_1/network/admin/listener.ora
Listener Log File         /u01/app/oracle/diag/tnslsnr/ls44/listener/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=ls44.genome.ulaval.ca)(PORT=1521)))
  (DESCRIPTION=(ADDRESS=(PROTOCOL=ipc)(KEY=EXTPROC1521)))
Services Summary...
Service "murin.genome.ulaval.ca" has 1 instance(s).
  Instance "murin", status READY, has 1 handler(s) for this service...
Service "murinXDB.genome.ulaval.ca" has 1 instance(s).
  Instance "murin", status READY, has 1 handler(s) for this service...
%%
</konsole>

===== Recouvrement de la base de données de MURIN en compabilité 11gR2 =====

  * Vérifier que le fichier ''.bash_profile'' de l'utilisateur ''oracle'' contienne les lignes suivantes, sinon les ajouter :

<file bash /home/oracle/.bash_profile>
export ORACLE_SID=murin
export ORAENV_ASK=NO
. /usr/local/bin/oraenv
</file>

  * passer sous le compte Oracle :

<konsole root>**# su - oracle**
The Oracle base has been set to /u01/app/oracle
</konsole>

  * Lancez SQL*PLUS et faite un ''SHUTDOWN IMMEDIATE'' de l'instance :
<konsole user>**$ sqlplus / as sysdba **
%%SQL*Plus: Release 12.2.0.1.0 Production on Fri Mar 17 15:59:37 2017

Copyright (c) 1982, 2016, Oracle.  All rights reserved.


Connected to:
Oracle Database 12c Enterprise Edition Release 12.2.0.1.0 - 64bit Production
%%
**SQL> SHUTDOWN IMMEDIATE;**
Database closed.
Database dismounted.
ORACLE instance shut down.
</konsole>

  * Exportez le SPFILE en PFILE temporaire :

<konsole>**SQL> CREATE PFILE='/tmp/murin_pfile_tmp' FROM SPFILE;**
File created.
</konsole>

  * Vérifier ensuite la valeur des paramètres suivants dans le fichiers

^ Paramètre ^ Valeur ^
| *.control_files | '/u01/app/oracle/oradata/murin/control01.ctl','/u02/oracle/recovery_area/murin/control02.ctl' |
| *.db_recovery_file_dest | '/u02/oracle/recovery_area' |
| *.db_recovery_file_dest_size | 60g |
| *.compatible | '11.2.0.3' |

<note warning>''*.compatible'' doit être mis à la version d'Oracle **sous laquelle les sauvegardes de MURIN ont été prises** (11.2.0.3), si vous laissez ce paramètre à ''12.2.0'', vous aurez un plantage ''ORA-00600: internal error code'' lors du ''STARTUP MOUNT'' suite à la réplication des fichiers de contrôle (//controlfiles//)</note>

  * Opération inverse récrer le SPFILE à partir du CONTROL FILE :

<konsole>**CREATE SPFILE FROM PFILE='/tmp/murin_pfile_tmp';**
File created.
</konsole>

  * Démarrez l'instance Oracle en NOMOUNT :

<konsole>**SQL> STARTUP NOMOUNT;**
%%ORACLE instance started.

Total System Global Area 4999610368 bytes
Fixed Size                  8630952 bytes
Variable Size            1358957912 bytes
Database Buffers         3623878656 bytes
Redo Buffers                8142848 bytes
%%
</konsole>


  * A présent sortez de SQL*PLUS et lancez RMAN :

<konsole>**$ rman TARGET / NOCATALOG**
%%Recovery Manager: Release 12.2.0.1.0 - Production on Fri Mar 17 16:30:45 2017

Copyright (c) 1982, 2017, Oracle and/or its affiliates.  All rights reserved.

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
channel ORA_DISK_1: SID=369 device type=DISK
replicating control file
input file name=/tmp/control_murin_bin.ctl
output file name=/u01/app/oracle/oradata/murin/control01.ctl
output file name=/u02/oracle/recovery_area/murin/control02.ctl%%
</konsole>

  * Démarrez l'instance en MOUNT :

<konsole>
**RMAN> STARTUP MOUNT;**
%%
database is already started
database mounted
released channel: ORA_DISK_1
%%
</konsole>

<note important>A partir de cet instant l'instance est en mode ARCHIVELOG (tel que stipulé dans les fichiers de contrôle que nous venons de restaurer)</note>


  * A présent que les fichiers de contrôle sont restaurés vous devriez voir la liste du contenu du jeu de sauvegarde qu'ils référencent :

<konsole user>**RMAN> LIST BACKUP SUMMARY;**
%%
List of Backups
===============
Key     TY LV S Device Type Completion Time #Pieces #Copies Compressed Tag
------- -- -- - ----------- --------------- ------- ------- ---------- ---
36228   B  0  A DISK        15-MAR-17       1       1       NO         COMPLET
36229   B  A  A DISK        15-MAR-17       1       1       NO         ARCHIVES AUX 2 HEURES
36231   B  0  A DISK        15-MAR-17       1       1       NO         COMPLET
36233   B  A  A DISK        15-MAR-17       1       1       NO         COMPLET ARCHIVELOG
36235   B  A  A DISK        15-MAR-17       1       1       NO         ARCHIVES AUX 2 HEURES
36237   B  A  A DISK        15-MAR-17       1       1       NO         ARCHIVES AUX 2 HEURES
36239   B  A  A DISK        15-MAR-17       1       1       NO         ARCHIVES AUX 2 HEURES
36241   B  A  A DISK        15-MAR-17       1       1       NO         ARCHIVES AUX 2 HEURES
36243   B  A  A DISK        15-MAR-17       1       1       NO         ARCHIVES AUX 2 HEURES
36245   B  A  A DISK        15-MAR-17       1       1       NO         ARCHIVES AUX 2 HEURES
36247   B  A  A DISK        15-MAR-17       1       1       NO         ARCHIVES AUX 2 HEURES
36249   B  A  A DISK        15-MAR-17       1       1       NO         ARCHIVES AUX 2 HEURES
36251   B  A  A DISK        15-MAR-17       1       1       NO         ARCHIVES AUX 2 HEURES
36253   B  A  A DISK        16-MAR-17       1       1       NO         ARCHIVES AUX 2 HEURES
36255   B  1  A DISK        16-MAR-17       1       1       NO         INCREMENTAL
36256   B  1  A DISK        16-MAR-17       1       1       NO         INCREMENTAL
36258   B  A  A DISK        16-MAR-17       1       1       NO         INCREMENTAL ARCHIVELOG
36259   B  F  A DISK        16-MAR-17       1       1       NO         TAG20170316T010630
(...)
%%
</konsole>

* Faites un CROSSCHECK pour vérifier que tous les //backup pieces// soient présent et accessibles (''found to be 'AVAILABLE' '')

<note important>Ne vous inquiétez pas du ''EXPIRED'' pour ce qui est dans ''/mnt/bkp1/murin-backup/MURIN/autobackup''</note>

<konsole user>**RMAN> CROSSCHECK BACKUP;**
%%
Starting implicit crosscheck backup at 17-MAR-17
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=858 device type=DISK
Crosschecked 18 objects
Finished implicit crosscheck backup at 17-MAR-17

Starting implicit crosscheck copy at 17-MAR-17
using channel ORA_DISK_1
Finished implicit crosscheck copy at 17-MAR-17

searching for all files in the recovery area
cataloging files...
no files cataloged

using channel ORA_DISK_1
crosschecked backup piece: found to be 'AVAILABLE'
backup piece handle=/mnt/bkp1/murin-backup/MURIN/backupset/2017_03_15/o1_mf_nnnd0_COMPLET_ddksmwfn_.bkp RECID=36228 STAMP=938660412
crosschecked backup piece: found to be 'AVAILABLE'
backup piece handle=/mnt/bkp1/murin-backup/MURIN/backupset/2017_03_15/o1_mf_annnn_ARCHIVES_AUX_2_HEURE_ddkxg02r_.bkp RECID=36229 STAMP=938664319
crosschecked backup piece: found to be 'AVAILABLE'
backup piece handle=/mnt/bkp1/murin-backup/MURIN/backupset/2017_03_15/o1_mf_nnnd0_COMPLET_ddkto7vo_.bkp RECID=36231 STAMP=938661479
crosschecked backup piece: found to be 'AVAILABLE'
backup piece handle=/mnt/bkp1/murin-backup/MURIN/backupset/2017_03_15/o1_mf_annnn_COMPLET_ARCHIVELOG_ddkxsy0n_.bkp RECID=36233 STAMP=938664701
crosschecked backup piece: found to be 'AVAILABLE'
backup piece handle=/mnt/bkp1/murin-backup/MURIN/backupset/2017_03_15/o1_mf_annnn_ARCHIVES_AUX_2_HEURE_ddl456z4_.bkp RECID=36235 STAMP=938671206
crosschecked backup piece: found to be 'AVAILABLE'
(...)
backup piece handle=/mnt/bkp1/murin-backup/MURIN/backupset/2017_03_16/o1_mf_annnn_INCREMENTAL_ARCHIVEL_ddn7bo8h_.bkp RECID=36258 STAMP=938739989
crosschecked backup piece: found to be 'EXPIRED'
backup piece handle=/mnt/bkp1/murin-backup/MURIN/autobackup/2017_03_16/o1_mf_s_938739990_ddn7bq5c_.bkp RECID=36259 STAMP=938739991
Crosschecked 18 objects
%%
</konsole>

  * Il faut ensuite déterminer le SCN jusqu'auquel le recouvrement se fera, pour ce faire listez tous les //archive logs// pour vous intéresser au dernier //backup piece// **qui ne soit pas une sauvegarde d'un //control file/SPFILE//** et notez le //Next SCN// du dernier //archive log// (ici 101261143) :

<konsole user>**RMAN> LIST BACKUP OF ARCHIVELOG ALL;**
%%
List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
36229   5.73M      DISK        00:00:27     15-MAR-17      
        BP Key: 36229   Status: AVAILABLE  Compressed: NO  Tag: ARCHIVES AUX 2 HEURES
        Piece Name: /mnt/bkp1/murin-backup/MURIN/backupset/2017_03_15/o1_mf_annnn_ARCHIVES_AUX_2_HEURE_ddkxg02r_.bkp

  List of Archived Logs in backup set 36229
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    23055   101199836  15-MAR-17 101204489  15-MAR-17

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
36233   1.64M      DISK        00:00:01     15-MAR-17      
        BP Key: 36233   Status: AVAILABLE  Compressed: NO  Tag: COMPLET ARCHIVELOG
        Piece Name: /mnt/bkp1/murin-backup/MURIN/backupset/2017_03_15/o1_mf_annnn_COMPLET_ARCHIVELOG_ddkxsy0n_.bkp

  List of Archived Logs in backup set 36233
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    23056   101204489  15-MAR-17 101205050  15-MAR-17

(...)


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
36258   4.01M      DISK        00:00:00     16-MAR-17      
        BP Key: 36258   Status: AVAILABLE  Compressed: NO  Tag: INCREMENTAL ARCHIVELOG
        Piece Name: /mnt/bkp1/murin-backup/MURIN/backupset/2017_03_16/o1_mf_annnn_INCREMENTAL_ARCHIVEL_ddn7bo8h_.bkp

  List of Archived Logs in backup set 36258
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    23069   101258560  16-MAR-17 101261143  16-MAR-17
%%
</konsole>

   * La restauration des fichiers et le recouvrement de la base de données peuvent commencer ! Vu que nous n'allons pas utiliser les mêmes emplacements pour les fichiers de données / index nous changeons les références aux fichiers de données au travers d'une série de ''SET NEWNAME'' avant de procéder à la restauration des fichiers de données à proprement parler (''RESTORE DATABASE'') et nous demandons ensuite à Oracle de prendre en compte les nouveaux chemins (''SWITCH DATAFILE ALL''). Bref, collez ceci dans la ligne de commande RMAN en **adapatant le SCN!! à votre cas** :

<file user>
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
RECOVER DATABASE UNTIL SCN 101261143;
}
</file>

<note important>Si à ce stade vous avez l'erreur ''ORA-01180'' / ''ORA-01110'' voyez les les notes à la fin de l'article.</note>

  * Le processus de restauration et recouvrement commence....  (comptez entre 5 à 10 minutes), tout à la fin vous devriez voir passer un ''media recovery complete'' suivi d'un ''Finished recover'' indiquant que tout s'est bien passé :

<konsole user>**RMAN> RUN {
SET NEWNAME FOR DATAFILE 1 TO '/u01/app/oracle/oradata/murin/system01.dbf';
SET NEWNAME FOR DATAFILE 2 TO '/u01/app/oracle/oradata/murin/sysaux01.dbf';
(...)
RESTORE DATABASE;
SWITCH DATAFILE ALL;
RECOVER DATABASE UNTIL SCN 101261143;
}**
%%
executing command: SET NEWNAME

executing command: SET NEWNAME
(...)

Starting restore at 17-MAR-17
using channel ORA_DISK_1

channel ORA_DISK_1: starting datafile backup set restore
channel ORA_DISK_1: specifying datafile(s) to restore from backup set
channel ORA_DISK_1: restoring datafile 00001 to /u01/app/oracle/oradata/murin/system01.dbf
channel ORA_DISK_1: restoring datafile 00003 to /u01/app/oracle/oradata/murin/undotbs01.dbf
(...)
Finished restore at 17-MAR-17

datafile 1 switched to datafile copy
input datafile copy RECID=1438 STAMP=938886387 file name=/u01/app/oracle/oradata/murin/system01.dbf
datafile 2 switched to datafile copy
input datafile copy RECID=1439 STAMP=938886387 file name=/u01/app/oracle/oradata/murin/sysaux01.dbf
datafile 3 switched to datafile copy
(...)
Starting recover at 17-MAR-17
using channel ORA_DISK_1
channel ORA_DISK_1: starting incremental datafile backup set restore
channel ORA_DISK_1: specifying datafile(s) to restore from backup set
destination for restore of datafile 00001: /u01/app/oracle/oradata/murin/system01.dbf
destination for restore of datafile 00003: /u01/app/oracle/oradata/murin/undotbs01.dbf
(...)
archived log file name=/u02/oracle/recovery_area/MURIN/archivelog/2017_03_17/o1_mf_1_23069_ddrpc69w_.arc thread=1 sequence=23069
channel default: deleting archived log(s)
archived log file name=/u02/oracle/recovery_area/MURIN/archivelog/2017_03_17/o1_mf_1_23069_ddrpc69w_.arc RECID=22698 STAMP=938886438
media recovery complete, elapsed time: 00:00:02
Finished recover at 17-MAR-17
%%
</konsole>

  * Une fois la restauration finie.... sortez de RMAN et revenez sur SQL*PLUS pour changer l'emplacement des //online redo logs// (nous ajouterons un second groupe un peu plus loin, ue fois la base de données ouverte) :

<konsole oracle>**# sqlplus / as sysdba**
**SQL> ALTER DATABASE RENAME FILE '/home/oracle/app/oracle/oradata/murin/redo01.log' TO '/u02/oracle/recovery_area/MURIN/onlinelog/redo01a.rdo';**
Database altered.
**SQL> ALTER DATABASE RENAME FILE '/home/oracle/app/oracle/oradata/murin/redo02.log' TO '/u02/oracle/recovery_area/MURIN/onlinelog/redo02a.rdo';**
Database altered.
**SQL> ALTER DATABASE RENAME FILE '/home/oracle/app/oracle/oradata/murin/redo03.log' TO '/u02/oracle/recovery_area/MURIN/onlinelog/redo03a.rdo';**
Database altered.
</konsole>

  * Vérifiez que les emplacements sont corrects, bien évidemment la colonne STATUS est vide (NULL) car la base de données n'est pas encore ouverte .... :

<konsole user>**SQL> set lin 150;
SQL> col member format a60;
SQL> select * from v$logfile;**
%%
    GROUP# STATUS  TYPE    MEMBER                                                       IS_     CON_ID
---------- ------- ------- ------------------------------------------------------------ --- ----------
         1         ONLINE  /u02/oracle/recovery_area/MURIN/onlinelog/redo01a.rdo        NO           0
         2         ONLINE  /u02/oracle/recovery_area/MURIN/onlinelog/redo02a.rdo        NO           0
         3         ONLINE  /u02/oracle/recovery_area/MURIN/onlinelog/redo03a.rdo        NO           0
%%
</konsole>

  * Il ne reste plus qu'à ouvrir la base de donnée en mode mise à jour et avec un RESETLOGS vu que nous venons de faire un PITR :

<konsole oracle>**SQL> ALTER DATABASE OPEN RESETLOGS UPGRADE;**
Database altered.
</konsole>

  * A présent nous devons changer les références des fichiers utilisés pour les tablespaces temsporaires (exige que la base soit ouverte) :

<konsole user>
**SQL> DROP TABLESPACE REPOS_TEMP  INCLUDING CONTENTS AND DATAFILES;**
%%
Tablespace dropped.
%%
**SQL> CREATE TEMPORARY TABLESPACE REPOS_TEMP TEMPFILE '/u01/app/oracle/oradata/murin/scm_reptmp.dbf' SIZE 10M AUTOEXTEND ON MAXSIZE 500M;**
%%
Tablespace created.
%%
**SQL> CREATE TEMPORARY TABLESPACE TEMP2 TEMPFILE '/u01/app/oracle/oradata/murin/temp02.dbf' SIZE 100m;**
%%
Tablespace created.
%%
**SQL> ALTER DATABASE DEFAULT TEMPORARY TABLESPACE TEMP2;**
%%
Database altered.
%%
**SQL> DROP TABLESPACE TEMP INCLUDING CONTENTS AND DATAFILES;**
%%
Tablespace dropped.
%%
**SQL> CREATE TEMPORARY TABLESPACE TEMP TEMPFILE '/u01/app/oracle/oradata/murin/temp01.dbf' SIZE 100M AUTOEXTEND ON MAXSIZE 10G;**
%%
Tablespace created.
%%
**SQL> ALTER DATABASE DEFAULT TEMPORARY TABLESPACE TEMP;**
%%
Database altered.
%%
**SQL> DROP TABLESPACE TEMP2 INCLUDING CONTENTS AND DATAFILES;**
%%
Tablespace dropped.
%%
</konsole>

  * Petite vérification :

<konsole user>**SQL> SET LINE 150;
SQL> COL NAME FORMAT A60;
SQL> SELECT FILE#,NAME FROM V$TEMPFILE;**
%%
     FILE# NAME
---------- ------------------------------------------------------------
         1 /u01/app/oracle/oradata/murin/temp01.dbf
         2 /u01/app/oracle/oradata/murin/scm_reptmp.dbf
%%
</konsole>

  * Ajoutez les membres supplémentaires pour les //redo logs// :

<konsole>
SQL> ALTER DATABASE ADD LOGFILE MEMBER '/u01/app/oracle/oradata/murin/redo01b.rdo' TO GROUP 1;
%%
Database altered.
%%
SQL> ALTER DATABASE ADD LOGFILE MEMBER '/u01/app/oracle/oradata/murin/redo02b.rdo' TO GROUP 2;
%%
Database altered.
%%
SQL> ALTER DATABASE ADD LOGFILE MEMBER '/u01/app/oracle/oradata/murin/redo03b.rdo' TO GROUP 3;
%%
Database altered.
%%
</konsole>

  * A ce stade, les //redo logs// sont ajouté mais ils sont invalides :

<konsole>**SQL> SELECT * FROM V$LOGFILE ORDER BY 1,4;**
%%
    GROUP# STATUS  TYPE    MEMBER                                                       IS_     CON_ID
---------- ------- ------- ------------------------------------------------------------ --- ----------
         1         ONLINE  /u02/oracle/recovery_area/MURIN/onlinelog/redo01a.rdo        NO           0
         1 INVALID ONLINE  /u01/app/oracle/oradata/murin/redo01b.rdo                    NO           0         
         2         ONLINE  /u02/oracle/recovery_area/MURIN/onlinelog/redo02a.rdo        NO           0
         2 INVALID ONLINE  /u01/app/oracle/oradata/murin/redo02b.rdo                    NO           0         
         3         ONLINE  /u02/oracle/recovery_area/MURIN/onlinelog/redo03a.rdo        NO           0
         3 INVALID ONLINE  /u01/app/oracle/oradata/murin/redo03b.rdo                    NO           0
%%
</konsole>

  * La solution consiste à réinitialiser les groupes de //redo logs//, 

<konsole>**SQL> ALTER DATABASE CLEAR LOGFILE GROUP 1;**
%%
Database altered.
%%
**SQL> ALTER DATABASE CLEAR LOGFILE GROUP 2;**
%%ALTER DATABASE CLEAR LOGFILE GROUP 2
*
ERROR at line 1:
ORA-01624: log 2 needed for crash recovery of instance murin (thread 1)
ORA-00312: online log 2 thread 1: '/u02/oracle/recovery_area/MURIN/onlinelog/redo02a.rdo'
ORA-00312: online log 2 thread 1: '/u01/app/oracle/oradata/murin/redo02b.rdo'
%%
**SQL> ALTER DATABASE CLEAR LOGFILE GROUP 3;**
%%
Database altered.
%%
</konsole>

<note important>L'erreur ''ORA-01624'' est tout à fait normale (on tente de réinitialiser un groupe en cours d'utilisation). Elle se produit ici au niveau du second groupe mais votre cas peut être différent. Ne vous arrêtez pas à cette erreur et faites le '' CLEAR LOGFILE GROUP'' pour les autres groupes</note> 

  * Il va falloir forcer Oracle à utiliser le prochain groupe de //redo log// :

<konsole>**SQL> ALTER SYSTEM SWITCH LOGFILE;**
%%
System altered.
%%
</konsole>

  * Nous ne sommes pas tirés d'affaire encore ! Le groupe de //redo log// a changé mais il reste à faire faire un //checkpoint// à la base de données pour que le groupe de //redo log// qui nous pose un souci passe à l'état inactif :

<konsole>**SQL> ALTER SYSTEM CHECKPOINT;**
%%
System altered.
%%
</konsole>

  * Normalement, le groupe problématique  (2 ici), est à présent inactif :

<konsole>**SQL> SELECT GROUP#, STATUS FROM V$LOG;**
%%
    GROUP# STATUS           
---------- ---------------- 
         1 CURRENT          
         2 INACTIVE         
         3 UNUSED           
%%
</konsole>

  * On tente de nouveau de le réinitialiser et cette fois l'opération réussi :

<konsole>**SQL> ALTER DATABASE CLEAR LOGFILE GROUP 2;**
%%
Database altered.
%%
</konsole>

  * Désormais tous les groupes sont valides (i.e. indiqués comme ''ONLINE'') :

<konsole>**SQL> SELECT * FROM V$LOGFILE ORDER BY 1,4;**
%%
    GROUP# STATUS  TYPE    MEMBER                                                       IS_     CON_ID
---------- ------- ------- ------------------------------------------------------------ --- ----------
         1         ONLINE  /u01/app/oracle/oradata/murin/redo01b.rdo                    NO           0
         1         ONLINE  /u02/oracle/recovery_area/MURIN/onlinelog/redo01a.rdo        NO           0
         2         ONLINE  /u01/app/oracle/oradata/murin/redo02b.rdo                    NO           0
         2         ONLINE  /u02/oracle/recovery_area/MURIN/onlinelog/redo02a.rdo        NO           0
         3         ONLINE  /u01/app/oracle/oradata/murin/redo03b.rdo                    NO           0
         3         ONLINE  /u02/oracle/recovery_area/MURIN/onlinelog/redo03a.rdo        NO           0 
%%
</konsole>
         
Les briques sont en place, il ne reste plus qu'à migrer !


===== Migration de la base de données en 12c =====

<note important>Cette phase est assez longue => environ une heure.</note>

  * Si ce n'est déjà fait, sortez de SQL*PLUS et lancez ceci :

<konsole>**$ cd $ORACLE_HOME/rdbms/admin
$ $ORACLE_HOME/perl/bin/perl catctl.pl -n 4 -l $ORACLE_HOME/diagnostics catupgrd.sql**
%%
Argument list for [catctl.pl]
Run in                c = 0
Do not run in         C = 0
Input Directory       d = 0
Echo OFF              e = 1
Simulate              E = 0
Forced cleanup        F = 0
(...)
Number of Cpus        = 12
Database Name         = murin
DataBase Version      = 11.2.0.3.0
Parallel SQL Process Count            = 4
Components in [murin]
    Installed [APEX APS CATALOG CATJAVA CATPROC CONTEXT EM JAVAVM ORDIM OWM SDO XDB XML XOQ]
Not Installed [DV MGW ODM OLS RAC WK]
*****************   Upgrading SDO   ****************
Restart  Phase #:81   [murin] Files:1    Time: 0s
Serial   Phase #:83   [murin] Files:1    Time: 34s
Serial   Phase #:84   [murin] Files:1    Time: 3s
Restart  Phase #:85   [murin] Files:1    Time: 0s
Serial   Phase #:86   [murin] Files:1    Time: 36s
Restart  Phase #:87   [murin] Files:1    Time: 1s
Parallel Phase #:88   [murin] Files:3    Time: 101s
Restart  Phase #:89   [murin] Files:1    Time: 0s
Serial   Phase #:90   [murin] Files:1    Time: 5s
Restart  Phase #:91   [murin] Files:1    Time: 0s
Serial   Phase #:92   [murin] Files:1    Time: 2s
Restart  Phase #:93   [murin] Files:1    Time: 0s
Parallel Phase #:94   [murin] Files:4    Time: 58s
Restart  Phase #:95   [murin] Files:1    Time: 0s
Serial   Phase #:96   [murin] Files:1    Time: 1s
Restart  Phase #:97   [murin] Files:1    Time: 0s
Serial   Phase #:98   [murin] Files:2    Time: 44s
Restart  Phase #:99   [murin] Files:1    Time: 0s
Serial   Phase #:100  [murin] Files:1    Time: 0s
Restart  Phase #:101  [murin] Files:1    Time: 0s
***********   Upgrading Misc. ODM, OLAP   **********
Serial   Phase #:102  [murin] Files:1    Time: 54s
****************   Upgrading APEX   ****************
Restart  Phase #:103  [murin] Files:1    Time: 1s
Serial   Phase #:104  [murin] Files:1    Time: 782s
Restart  Phase #:105  [murin] Files:1    Time: 0s
***********   Final Component scripts    ***********
Serial   Phase #:106  [murin] Files:1    Time: 0s
*************   Final Upgrade scripts   ************
Serial   Phase #:107  [murin] Files:1    Time: 63s
**********   End PDB Application Upgrade   *********
Serial   Phase #:108  [murin] Files:1    Time: 0s
*******************   Migration   ******************
Serial   Phase #:109  [murin] Files:1    Time: 72s
Serial   Phase #:110  [murin] Files:1    Time: 0s
Serial   Phase #:111  [murin] Files:1    Time: 65s
*****************   Post Upgrade   *****************
Serial   Phase #:112  [murin] Files:1    Time: 264s
****************   Summary report   ****************
Serial   Phase #:113  [murin] Files:1    Time: 1s
Serial   Phase #:114  [murin] Files:1    Time: 0s

------------------------------------------------------
Phases [0-115]         End Time:[2017_03_17 21:36:14]
------------------------------------------------------


%%
</konsole>
<note important>Il y a un problème connu avec la base de données de production au niveau de la table $AUD qui fait planter la fin de la mise à jour.... ce n'est pas un drame il faut terminer le processus à la main.
</note>

  * Revenir dans SQL*PLUS pour terminer la migration et lancer la recompilaton de tous les objets de la base de données, là aussi cela prend quelques minutes et il faut pas s'inquiéter des 190 erreurs restantes. il s'agit d'objets relatifs à Oracle Workflow  Server (OWF_), Oracle Space Manager (QUEST_SPC_) et d'objets de quelques qui nous sont propres mais inutilisés. Ces objets sont d'ailleurs aussi invalides dans l'environnement d'origine....

<konsole>**$ sqlplus / as sysdba
SQL> @utlprp 8**
(...)
**SQL> SELECT COUNT(*) FROM DBA_OBJECTS WHERE STATUS = 'INVALID' AND OBJECT_TYPE IN ('PACKAGE','FUNCTION','PROCEDURE');**
%%
  COUNT(*)
----------
       190
%%
</konsole>


  * Pour voir lequels sont invalides :

<konsole>**$ SQL> SET LINE 150;
SQL> COL NAME FORMAT A80;
SQL> SELECT OBJECT_TYPE, OWNER||'.'||OBJECT_NAME NAME FROM DBA_OBJECTS WHERE STATUS='INVALID' AND OBJECT_TYPE IN ('PACKAGE','FUNCTION','PROCEDURE');;**
</konsole>

  * A présent arrêtez l'instance Oracle :

<konsole>**$ SHUTDOWN IMMEDIATE**
%%Database closed.
Database dismounted.
ORACLE instance shut down
%%
</konsole>

  * Editez le PFILE créé au début de la démarche (vous pouvez le créer selon les explications données ci-avant si vous l'aviez effacé entretemps) et modifiez le paramètre de compatibilité pour ''*.compatible='12.2.0.1''

  * Régénerez le SPFILE :

<konsole>**SQL> CREATE SPFILE FROM PFILE='/tmp/murin_pfile_tmp'**
%%
File created.
%%
</konsole>

  * Démarrez l'instance Oracle:

<konsole>**SQL> STARTUP**
%%ORACLE instance started.

Total System Global Area 4999610368 bytes
Fixed Size                  8630952 bytes
Variable Size            1358957912 bytes
Database Buffers         3623878656 bytes
Redo Buffers                8142848 bytes
Database mounted.
Database opened.
%%
</konsole>

Et voila pour la première phase, la base de données est à présent en Oracle 12c :)

===== Déploiement d'OHS 12.1 =====

<note warning>Détail fondamental : OHS supportait jusqu'à la version 12.1 (dernière en date 12.1.3) ''mod_plsql'' (considéré comme obsolète) qui est une interface entre des URLs de pages Web et des procédures stockées APEX en PL/SQL. //mod_plsql// a été supprimé depuis OHS 12.2 au profit des //Oracle REST Data Services// (ORDS). Il faut absolument une version d'OHS antérieure à 12.2 pour cette section.</note>

==== Déploiement de la version de base ====

  * Murin étant une application Web avec quelques pages statiques et une partie APEX nous allons utiliser Oracle HTTP Server (OHS) 12.1.3 dont nous avons une archive sur ''/is1'', la copier sur le serveur et la décompresser dans un répetoire de travail comme ''/tmp''

  * Lancez ensuite l'installation (vous devez être sous compte ''oracle''), et tout comme pour l'installation d'Oarcle database en mesure de lancer des clients X11 (interface graphique) :

<konsole>**$ /tmp/fmw_12.1.3.0.0_ohs_linux64.bin**
%%
%....................................................................................................100%
Launcher log file is /tmp/OraInstall2017-03-20_11-11-57AM/launcher2017-03-20_11-11-57AM.log.
Starting Oracle Universal Installer

Checking if CPU speed is above 300 MHz.   Actual 2000.091 MHz    Passed
Checking monitor: must be configured to display at least 256 colors.   Actual 16777216    Passed
Checking swap space: must be greater than 512 MB.   Actual 16777212 MB    Passed
Checking if this platform requires a 64-bit JVM.   Actual 64    Passed (64-bit not required)
Checking temp space: must be greater than 300 MB.   Actual 12384 MB    Passed

Preparing to launch the Oracle Universal Installer from /tmp/OraInstall2017-03-20_11-11-57AM
%%
</konsole>

  * A présent suivre les étapes proposées par l'assistant et renseigner les informations comme suit:

^ Etape ^ Information à donner ^
| Welcome | Aucune, cliquez simplement sur //Next >// |
| Oracle Home | Donnez comme emplacement ''/u01/app/oracle/Middleware/Oracle_Home'' |
| Installation type | Sélectionnez ''Standalone HTTP Server'' (nous n'avons pas pas de serveur WebLogic) |
| Prerequisite checks | Vérifiez que tout est vert, cliquez simplement sur //Next >// |
| Security updates | Décocher //I wish to receive security updates// (prudence....) |
| Installation summary | Aucune, cliquez simplement sur //Install// |
| Installation complete | Aucune, cliquez simplement sur //Finish// |

  * Le produit à présent installé et il va nous falloir configurer une instance OHS. Pour ce faire, lancez le script ''config.sh'' qui se situe dans le répertoire ''/u01/app/oracle/Middleware/Oracle_Home/oracle_common/common/bin'' là aussi c'est un assistant d'installation.

<konsole>**$ /u01/app/oracle/Middleware/Oracle_Home/oracle_common/common/bin/config.sh**
</konsole>

^ Etape ^ Information à donner ^
| Create domain | Cocher l'option //Create a new domain// et laissez le choix proposé par défaut pour le chemin => ''/u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain'' |
| Templates | Cocher //Oracle HTTP Server Standalone// |
| JDK Selection | Mettre la référence du JDK système (la version du JDK proposée est trop ancienne => trous de sécurité !) donc => /usr/lib/jvm/java-1.8.0 |
| System components | Dans le tableau, laissez les choix proposés par défaut, cliquez simplement sur //Next >// |
| OHS server |Admin host: laissez la proposition par défaut\\ Admin port : laissez la proposition par défaut\\ Listen address : spécifier l'adresse IP du serveur (ex. 192.168.3.44)\\ Listen port : laissez la proposition par défaut **7777**\\ SSL Listen port : laissez la proposition par défaut **4443**\\ Server Name : changer pour le FQDN du serveur, ex. =>  ''http://ls44.genome.ulaval.ca'' |
| Node Manager |Laissez coché //Per domain default location// \\ Login: nmadmin\\ Password : un mot de passe de votre choix (ne l'oubliez pas !!!)|
|Configuration summary|Cliquez simplement sur //Create//|
|Configuration progress|Attendre.... Quelques minutes|
|End of configuration|Cliquer simplement sur //Finish//|

  * Ouvrez une seconde session de travail et de là lancez Node Manager (cela prends quelques instant, laissez Node Manager rouler) :
<konsole root>**# /u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain/bin/startNodeManager.sh**
%%
NODEMGR_HOME is already set to /u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain/nodemanager
(...)
base_domain -> /u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain

<Mar 20, 2017 12:42:50 PM EDT> <INFO> <Node manager v12.1.3 #1604337>
<Mar 20, 2017 12:42:50 PM EDT> <INFO> <Secure socket listener started on port 5556, host localhost/127.0.0.1>
%%
</konsole>

  * Démarrer l'instance OHS que nous venons de configurer :

<konsole root>**/u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain/bin/startComponent.sh ohs1**
%%Starting system Component ohs1 ...

Initializing WebLogic Scripting Tool (WLST) ...

Welcome to WebLogic Server Administration Scripting Shell

Type help() for help on available commands

Reading domain from /u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain
 
 
Please enter Node Manager password:  ********* <<< le mot de passe que vous avez indiqué lors de la configuration du composant OHS1

Connecting to Node Manager ...
Successfully Connected to Node Manager.
Starting server ohs1 ...
Successfully started server ohs1 ...
Successfully disconnected from Node Manager.


Exiting WebLogic Scripting Tool.

Done
%%
</konsole>

  * La configuration de base est fonctionnelle, testez avec votre navigateur Web une requête sur sur les ports 7777 et 4443 devraient répondre. Il nous reste à ajuster quelques paramètres....

  * Stoppez l'intance OHS1 :

<konsole root>**/u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain/bin/stopComponent.sh ohs1**
%%
Initializing WebLogic Scripting Tool (WLST) ...

Welcome to WebLogic Server Administration Scripting Shell

Type help() for help on available commands

Reading domain from /u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain
 
 
Please enter Node Manager password: ********* 
Connecting to Node Manager ...
Successfully Connected to Node Manager.
Killing server ohs1 ...
Successfully killed server ohs1
Successfully disconnected from Node Manager.
%%
</konsole>

==== Application des patches ====

<note important>Il existe un bug connu((Voir [https://support.oracle.com/epmos/faces/DocumentDisplay?_afrLoop=379339550664467&parent=SrDetailText&sourceId=3-18591284421&id=1599750.1&_afrWindowMode=0&_adf.ctrl-state=17solbha3m_200|1599750.1|Document ID 1599750.1] sur My Oracle Support)) chez Oracle qui empêche OHS de se mettre en écoute sur un port non-privilégié (i.e. < 1024). La solution réside dans l'application du patch #17533212 qui est disponible dans le répertoire contenant les archives Oracle sous la forme d'un fichier ZIP => ''OHS_12c_p17533212_121200_Linux-x86-64.zip''.</note>

  * Transférez le fichier ''OHS_12c_p17533212_121200_Linux-x86-64.zip'' dans le répertoire ''/tmp'' sur ls44 et décompressez-le :

<konsole>** $ cd /tmp
$ unzip -x OHS_12c_p17533212_121200_Linux-x86-64.zip**
</konsole>

  * Passez sous le compte ''oracle'' :

<konsole>**$ su - oracle**</konsole>

  * Modifiez les variables ''ORACLE_HOME'' et ''PATH'' comme suit:

<konsole>**$ OLD_ORACLE_HOME=$ORACLE_HOME
$ export ORACLE_HOME=/u01/app/oracle/Middleware/Oracle_Home
$ OLD_PATH=$PATH
$ export PATH=$ORACLE_HOME:/OPatch**
</konsole>

   * Appliquez le patch :

<konsole>**$ opatch apply /tmp/17533212**
%%Oracle Interim Patch Installer version 13.2.0.0.0
Copyright (c) 2014, Oracle Corporation.  All rights reserved.


Oracle Home       : /u01/app/oracle/Middleware/Oracle_Home
Central Inventory : /u01/app/oraInventory
   from           : /u01/app/oracle/Middleware/Oracle_Home/oraInst.loc
OPatch version    : 13.2.0.0.0
OUI version       : 13.2.0.0.0
Log file location : /u01/app/oracle/Middleware/Oracle_Home/cfgtoollogs/opatch/17533212_Oct_24_2018_11_12_50/apply2018-10-24_11-12-44AM_1.log


OPatch detects the Middleware Home as "/u01/app/oracle/Middleware/Oracle_Home"

Oct 24, 2018 11:12:50 AM oracle.sysman.oii.oiii.OiiiInstallAreaControl initAreaControl
INFO: Install area Control created with access level  0
Applying interim patch '17533212' to OH '/u01/app/oracle/Middleware/Oracle_Home'
Verifying environment and performing prerequisite checks...
All checks passed.

Please shutdown Oracle instances running out of this ORACLE_HOME on the local system.
(Oracle Home = '/u01/app/oracle/Middleware/Oracle_Home')


Is the local system ready for patching? [y|n]
%%</konsole>

  * Répondre ''y'' à la question posée par opatch :

<konsole>%%Is the local system ready for patching? [y|n]
y
User Responded with: Y
Backing up files...

Patching component oracle.ha, 12.1.2.0.0...

Verifying the update...
Patch 17533212 successfully applied
Log file location: /u01/app/oracle/Middleware/Oracle_Home/cfgtoollogs/opatch/17533212_Oct_24_2018_11_12_50/apply2018-10-24_11-12-44AM_1.log

OPatch succeeded.%%</konsole>

   * Remettre les variables d'origine:

<konsole>**$ export PATH=OLD_PATH
$ export ORACLE_HOME=OLD_ORACLE_HOME
$ unset OLD_PATH
$ unset OLD_ORACLE_HOME**</konsole>

   * Oracle stipule de faire ensuite ceci (voir le fichier ''README'' du patch):

  The next steps must be performed as the root user. If you do not have root access, have the system administrator perform these steps.
  a.
  i) Change ownership of the file to root: chown root $ORACLE_HOME/oracle_common/bin/hasbind
  ii) Change the permissions on the file as follows: chmod 4755 $ORACLE_HOME/oracle_common/bin/hasbind'''


==== Configuration pour l'utilisation des ports standards 443 et 80  ====

  * Assurez-vous de que les directives ''VirtualHost'' et ''Listen'' sont comme suit pour la configuration SSL/TLS:

<file text /u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain/config/fmwconfig/components/OHS/instances/ohs1/ssl.conf>
(...)
Listen 443 #OHS_SSL_PORT
(...)
##
## SSL Virtual Host Context
##
<VirtualHost *:443> #OHS_SSL_VH
(...)
</file>

  * Changez le port par défaut (7777) pour 80 :

<file text /u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain/config/fmwconfig/components/OHS/instances/ohs1/httpd.conf>
(...)
Listen ls44.genome.ulaval.ca:80   #OHS_LISTEN_PORT
(...)
ServerName http://ls44.genome.ulaval.ca:80  
</file>

  * Vérifiez si vous avez un fichier nommé ''/etc/cap.ora'', si ce n'est pas le cas il faut le créer((Voir [https://docs.oracle.com/middleware/1212/webtier/HSADM/getstart.htm#HSADM849|Prcéodures OHS 12c])). Vu qu'on connait le groupe primaire de l'utilisateur ''oracle'' qui est ''oinstall'' :

<konsole root>**%%# echo 'oinstall:bind' >> /etc/cap.ora%%**
# chmod 644 /etc/cap.ora</konsole>

<note warning>Si ''/etc/cap.ora'' n'existe pas (ou n'a pas les bonnes permissions) vous aurez une erreur ''(13)Permission denied: make_sock: could not bind to address...'' au démarrage de l'instance OHS et ce, même si vous aviez suivi les étapes de post-installation du patch #17533212 données par Oracle.</note>

  * A ce stade le démarrage d'OHS ne devrait pas poser de problème. 
==== Configuration de mod_plsql ====

    * Editez le fichier ''/u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain/config/fmwconfig/components/OHS/instances/ohs1/mod_plsql/dads.conf'' pour configurer ''mod_plsql'' :

<file text /u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain/config/fmwconfig/components/OHS/instances/ohs1/mod_plsql/dads.conf>
<Location /murin>
    SetHandler pls_handler
    Order allow,deny
    Allow from All
    PlsqlDatabaseConnectString IP_du_serveur_BD:1521:MURIN SIDFormat  <<<<<< Mettre l'adresse IP de l'instance Oracle
    PlsqlNLSLanguage american_america.WE8ISO8859P1
    PlsqlAuthenticationMode Basic
</Location>
</file>

<note important>N'oubliez pas de changer l'adresse IP.... Attention à ne pas mettre celle de l'environnement de production... sinon.... ouch!</note>

  * A présent placez-vous dans le répertoire ''/u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain/config/fmwconfig/components/OHS/instances/ohs1''

  * Décompressez-y le contenu statique de MURIN :
<konsole root>**# tar -xzvf /tmp/murin-static.tar.gz**
</konsole>
 
  * Connexion de l'utilisateur/groupe propriéraire :

<konsole root>**# chown -Rv oracle:oinstall murin**
</konsole>

  * A présent il éditez le fichier ''httpd.conf'' situé dans le même répertoire :
    * Ligne 310 : changez le chemin donné pour ''DocumentRoot'' par => ''DocumentRoot "${ORACLE_INSTANCE}/config/fmwconfig/components/${COMPONENT_TYPE}/instances/${COMPONENT_NAME}/murin"''
    * Ligne 338 : Même chose, adaptez le chemin donné à la directive ''Directory'' => ''<Directory "${ORACLE_INSTANCE}/config/fmwconfig/components/${COMPONENT_TYPE}/instances/${COMPONENT_NAME}/murin">''
    * Ligne 476 : Changer le chemin d'alias de ''cgi-bin'' pour => '' ScriptAlias /cgi-bin/ "${ORACLE_INSTANCE}/config/fmwconfig/components/${COMPONENT_TYPE}/instances/${COMPONENT_NAME}/murin/cgi-bin/"''

  * Démarrez à nouveau OHS1 :

<konsole root>** #/u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain/bin/startComponent.sh ohs1**
%%
Starting system Component ohs1 ...

Initializing WebLogic Scripting Tool (WLST) ...

Welcome to WebLogic Server Administration Scripting Shell

Type help() for help on available commands

Reading domain from /u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain
 
 
Please enter Node Manager password:
Connecting to Node Manager ...
Successfully Connected to Node Manager.
Starting server ohs1 ...
Successfully started server ohs1 ...
Successfully disconnected from Node Manager.
%%
</konsole>

  * A présent la page de MURIN devrait s'afficher dans un navigateur = http://serveur_murin:7777 cliquez ensuite sur le lien //Séquençage// une fenêter d'authentification s'affiche.., (faites un test avec un compte client si vous vous connaissez son login / mot de passe).

===== Mise en place des sauvegardes =====

  * Créer les répertoires qui contiendront les sauvegardes (l'un sera à l'image de l'autre), 

<konsole root>**# mkdir /u01/app/oracle/oradata/murin/murin-backups/backupsets 
# mkdir /u01/app/oracle/oradata/murin/murin-backups/files
# mkdir /u02/oracle/murin-backups/backupsets
# mkdir /u02/oracle/murin-backups/files**
</konsole>

 * Mettre le propriétaire adéquat :

<konsole root>**# chown -R oracle:oinstall /u01/app/oracle/oradata/murin/murin-backups
# chown -R oracle:oinstall /u02/oracle/murin-backups**
</konsole>

 * Décompresser l'archive ''scripts-sauvegarde-murin.tar.gz'' dans le répertoire ''/home/oracle'' :

<konsole root>**# tar -zxvpf scripts-sauvegarde-murin.tar.gz -C /home/oracle**
</konsole>

  * A présent il va falloir adapter le //controlfile// Oracle ce qui se fait depuis RMAN :

<konsole root>**# su - oracle
$ rman target / nocatalog**
</konsole>

  * Pour commencer, il faut changer l'emplacement par défaut qui est dans la FRA pour spécifier un double emplacement et fixer le nombre de copies des fichiers de données et //archivelogs// Oracle à 2 :

<konsole>**RMAN> CONFIGURE DATAFILE BACKUP COPIES FOR DEVICE TYPE DISK TO 2;
RMAN> CONFIGURE ARCHIVELOG BACKUP COPIES FOR DEVICE TYPE DISK TO 2;
RMAN> CONFIGURE CHANNEL DEVICE TYPE DISK FORMAT   '/u01/app/oracle/oradata/murin/murin-backups/backupsets/%d_DB_%u_%s_%p',   '/u02/oracle/murin-backups/backupsets/%d_DB_%u_%s_%p';**
</konsole>

  * Changer ensuite la rétension pour une fenêtre de 14 jours :

<konsole>**RMAN> CONFIGURE RETENTION POLICY TO RECOVERY WINDOW OF 14 DAYS;**
</konsole>

<note important>Par défaut les entrées du //controlfile// relatives aux sauvegardes ont une durée de vie de 7 jours, la formule de calcul à utiliser est : durée de la rétention + intervalle entre deux sauvegardes complètes + 1. Ici : durée de rétention de 14 jours avec 7 jours entre deux sauvegardes complètes + 1 => 14+7+1 = 22 jours</note>

  * Il faut ensuite, depuis SQL*PLUS*  changer le paramètre ''CONTROL_FILE_RECORD_KEEP_TIME'' :

<konsole>**SQL> ALTER SYSTEM SET CONTROL_FILE_RECORD_KEEP_TIME=22 SCOPE=BOTH;**
</konsole>

  * Créez ensuite les travaux cron de sauvegarde. Pour ce faire créez le fichier suivant dans ''/etc/crond.d'', pensez à décommenter les lignes ! lorsque l'environnement est prêt :

<file text /etc/cron.d/sauvegardes-oracle>
# Sauvegarde des archivelogs Oracle toutes les 2 heures
#0 */2 * * * oracle /home/oracle/sauvegarde-archive-log.sh

# Sauvegarde complete une fois par semaine a 03h00AM
#0 3 */7 * * oracle /home/oracle/sauvegarde-complete.sh

# Sauvegarde incrementielle cumulative tous les jours 01h00AM
#0 1 * * * oracle /home/oracle/sauvegarde-cumulative.sh
</file>


===== Migration des scripts de traitement et CGI =====

==== Installation du module HTTP::File pour le compte oracle ====

Ce module est requis par les scripts CGI sous ''/cgi-bin/''.

  * Assurez-vous que le fichier .bashrc sous ''/home/sequence'' contienne ceci:

<file >
PATH="/home/sequence/perl5/bin${PATH:+:${PATH}}"; export PATH;
PERL5LIB="/home/sequence/perl5/lib/perl5${PERL5LIB:+:${PERL5LIB}}"; export PERL5LIB;
PERL_LOCAL_LIB_ROOT="/home/sequence/perl5${PERL_LOCAL_LIB_ROOT:+:${PERL_LOCAL_LIB_ROOT}}"; export PERL_LOCAL_LIB_ROOT;
PERL_MB_OPT="--install_base \"/home/sequence/perl5\""; export PERL_MB_OPT;
PERL_MM_OPT="INSTALL_BASE=/home/sequence/perl5"; export PERL_MM_OPT;
</file>

  * Assurez-vous que le fichier ''.bash_profile'' sous ''/home/sequence'' contienne ceci:

<file bash /home/oracle/.bash_profile>
# Source global definitions
if [ -f /etc/bashrc ]; then
        . /etc/bashrc
fi

export ORACLE_SID=murin
export ORAENV_ASK=NO
. /usr/local/bin/oraenv

</file>

  * Passez sous l'identité ''oracle'' 

<konsole root>**# su - oracle**
</konsole>

  * Lancez SQL*PLUS et dé-vérouillez le compte ''SCOTT'' (et mettre le mote de passe ''tiger'')((cette étape est facultative à ce stade, ceci sert en fait à débloquer le compte ''scott''qui sera utilisé par un test plus loin)) :

<konsole>**SQL> ALTER USER SCOTT IDENTIFIED BY tiger ACCOUNT UNLOCK;**
User altered.
</konsole>

  * A présent lancer CPAN, vu qu'il s'agit d'un premier lancement quelques questions vous seront posées. Acceptez toutes les propositions par défaut.

<konsole>**$ cpan**
%%Loading internal null logger. Install Log::Log4perl for logging messages

CPAN.pm requires configuration, but most of it can be done automatically.
If you answer 'no' below, you will enter an interactive dialog for each
configuration option instead.

Would you like to configure as much as possible automatically? [yes] 
(...)
%%
</konsole>

  * Installer le module ''Test::Warn'' (forcer l'installation) :

<konsole>**$ cpan[1]> force install Test::Warn**
</konsole>

  * Installer ensuite **dans l'ordre** les modules suivants sur le même principe cette fois sans utiliser le mot-clé ''force'' sur la ligne de commande de ''cpan'' :
     * ''Test''
     * ''Test::Most''
<konsole>**$ cpan[1]> install Test**
</konsole>

  * Installer le module ''HTTP:File'' :

<konsole>**$ cpan[1]> force install 'HTTP:File'**
%%Running install for module 'HTTP:File'
Checksum for /home/oracle/.cpan/sources/authors/id/P/PY/PYTHIAN/DBD-Oracle-1.74.tar.gz ok
---- Unsatisfied dependencies detected during ----
----      PYTHIAN/DBD-Oracle-1.74.tar.gz      ----%%
</konsole>

  * Une fois l'installation effectuée, revenez comme ''root''

<konsole>**$ exit**
</konsole>

==== Installation du module DBD::Oracle pour le compte sequence ====

Les scripts de traitement du génotypage sont des script PERL qui utilisent le module ''DBD::Oracle'' qu'il va falloir installer. Pour ce faire il faut installer une version de PERL qui est plus récente que la version 5.10 qui vient de base avec CentOS 6.x. Nous allons donc prendre la version 5.24 qui vient avec la SCL.

  * Assurez-vous que le fichier .bashrc sous ''/home/sequence'' contienne ceci:

<file >
PATH="/home/sequence/perl5/bin${PATH:+:${PATH}}"; export PATH;
PERL5LIB="/home/sequence/perl5/lib/perl5${PERL5LIB:+:${PERL5LIB}}"; export PERL5LIB;
PERL_LOCAL_LIB_ROOT="/home/sequence/perl5${PERL_LOCAL_LIB_ROOT:+:${PERL_LOCAL_LIB_ROOT}}"; export PERL_LOCAL_LIB_ROOT;
PERL_MB_OPT="--install_base \"/home/sequence/perl5\""; export PERL_MB_OPT;
PERL_MM_OPT="INSTALL_BASE=/home/sequence/perl5"; export PERL_MM_OPT;
</file>

  * Assurez-vous que le fichier ''.bash_profile'' sous ''/home/sequence'' contienne ceci:

<file>
# Source global definitions
if [ -f /etc/bashrc ]; then
        . /etc/bashrc
fi
</file>

  * Passez sous l'identité ''sequence'' 

<konsole root>**# su - sequence**
</konsole>

  * Sortez de SQL*PLUS et chargez les variables d'environnement :

<konsole>**$ source /opt/rh/rh-perl524/enable**
</konsole>

  * A présent lancer CPAN, vu qu'il s'agit d'un premier lancement quelques questions vous seront posées. Acceptez toutes les propositions par défaut.


<konsole>**$ cpan**
%%Loading internal null logger. Install Log::Log4perl for logging messages

CPAN.pm requires configuration, but most of it can be done automatically.
If you answer 'no' below, you will enter an interactive dialog for each
configuration option instead.

Would you like to configure as much as possible automatically? [yes] 
(...)
%%
</konsole>

  * Installer le module ''Test::Warn'' (forcer l'installation) :

<konsole>**$ cpan[1]> force install Test::Warn**
</konsole>

  * Installer ensuite **dans l'ordre** les modules suivants sur le même principe cette fois sans utiliser le mot-clé ''force'' sur la ligne de commande de ''cpan'' :
     * ''Test''
     * ''Test::Most''
<konsole>**$ cpan[1]> install Test**
</konsole>

  * Installer le module ''DBD:Oracle'' (forcer l'installation) :

<konsole>**$ cpan[1]> force install 'DBD:Oracle'**
%%Running install for module 'DBD::Oracle'
Checksum for /home/oracle/.cpan/sources/authors/id/P/PY/PYTHIAN/DBD-Oracle-1.74.tar.gz ok
---- Unsatisfied dependencies detected during ----
----      PYTHIAN/DBD-Oracle-1.74.tar.gz      ----%%
</konsole>

  * Normalement la connectivité Oracle en PERL devrait à présent être opérationnelle... Petite vérification avec le script PERL suivant :

<file perl /tmp.test.pl>
#!/usr/bin/env perl
use strict;
use DBI;
my $db = DBI->connect( "dbi:Oracle:Murin", "scott", "tiger" )
    || die( $DBI::errstr . "\n" );
$db->{AutoCommit}    = 0;
$db->{RaiseError}    = 1;
$db->{ora_check_sql} = 0;
$db->{RowCacheSize}  = 16;
my $SEL = "SELECT * FROM EMP";
my $sth = $db->prepare($SEL);
$sth->execute();
 
while ( my @row = $sth->fetchrow_array() ) {
    foreach (@row) {
        $_ = "\t" if !defined($_);
        print "$_\t";
    }
    print "\n";
}
 
END {
    $db->disconnect if defined($db);
}
</file>

  * Lancez le script vous devriez voir un résulat

<konsole>** perl -w /tmp/test.pl**
%%1       Pascal          Info     
1       Pascal          Info%%
(...)
</konsole>

  * Repassez sous le compte ''oracle'', relancez SQL*PLUS et re-vérouillez le compte ''SCOTT'' :


==== Installation des modules PERL supplémentaires pour le compte sequence ====

Les modules PERL suivants sont requis pour l'exécution des scripts PERL sous le répertoire ''~/bin'' de l'utilisateur ''sequence'': 

  * Mail::Sendmail
  * HTML::Entities

Utilisez cpan comme montré ci-avant. Si des tests échouent forcez l'installation avec ''force install''.


===== Rafraîchissement des données depuis une sauvegarde de l'environnement « live »  =====

  * Lancer RMAN et supprimer toutes ls sauvegardes => ''DELETE BACKUP;'' et confirmer
  * Faire un SHUTDOWN de l'instance Oracle
  * Remettre le paramètre de compatibilité du SPFILE à la version de la sauvegarde (donc 11.2)
  * Supprimer les fichiers DBF et les redo logs dans ''/u01/app/oracle/oradata/murin'' 
  * Reprendre la procédure de restauration de la base de donnée ci-avant, néanmoins noter que le ''RESTORE DATABASE'' va planter avec une erreur ORA-01180 et ORA-01110 sur ''system01.dbf'' du fait que vous utilisez la mauvaise //incarnation// de la base de données :
      * Depuis RMAN => ''list incarnation;'' 
      * Prenez l'avant dernière //incarnation// (il ne devrait y en avoir que deux en tout....) =>  ''reset database to incarnation 1;''
  * Workaround pour le tablespace temporaire ''temp01.dbf'' : suivre la procédure mais au lieu d'utiliser ''temp2'', en faire un de plus (temp3). Passer ensuite temp3 par défaut au lieu de temp2.
  * ''/u01/app/oracle/product/12.2.0/dbhome_1/perl/bin/perl: symbol lookup error: /home/oracle/perl5/lib/perl5/x86_64-linux-thread-multi/auto/List/Util/Util.so: undefined symbol: Perl_Istack_sp_ptr'' => Faire ''unset PERL5LIB'' (et le remettre une fois catctl.pl utilisé).
