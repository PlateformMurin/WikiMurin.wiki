====== Démarrage et arrêt de MURIN ======

Le présent article donne la marche à suivre pour démarrer et arrêter l'application MURIN. Il suppose que vous soyez ''root'' sur le serveur ls44 et que vous ayez en main le fichier Keepass des mots de la passe de la bioinformatique.


===== Démarrage de MURIN =====

  * S'impersonifier comme utilisateur ''oracle''

<konsole root>**# su - oracle**
</konsole>

  * Ouvrez une session comme //sysdba// sur l'instance Oracle :

<konsole>**$ sqlplus / as sysdba**
%%SQL*Plus: Release 12.2.0.1.0 Production on Mon Jan 7 12:37:09 2019

Copyright (c) 1982, 2016, Oracle.  All rights reserved.


Connected to an idle instance:
Oracle Database 12c Enterprise Edition Release 12.2.0.1.0 - 64bit Production%%
</konsole>

  * Démarrez l'instance Oracle :

<konsole>**SQL> STARTUP**
ORACLE instance started. 
Total System Global Area 4999610368 bytes 
Fixed Size 8630952 bytes 
Variable Size 1358957912 bytes 
Database Buffers 3623878656 bytes 
Redo Buffers 8142848 bytes 
Database mounted. 
Database opened.
</konsole>

  * Sortez ensuite de SQL*PLUS et lancez ensuite NodeManager comme suit:

<konsole>**$ /u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain/bin/startNodeManager.sh**
NODEMGR_HOME is already set to /u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain/nodemanager
(...)
base_domain -> /u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain
<Mar 20, 2017 12:42:50 PM EDT> <INFO> <Node manager v12.1.3 #1604337>
<Mar 20, 2017 12:42:50 PM EDT> <INFO> <Secure socket listener started on port 5556, host localhost/127.0.0.1>
</konsole>

  * Ouvrez une seconde session SSH sur ls44 comme ''root'', s'impersonifier comme ''oracle'' et lancer le composant OHS :


<konsole>**/u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain/bin/startComponent.sh ohs1**
%%Starting system Component ohs1 ...

Initializing WebLogic Scripting Tool (WLST) ...

Welcome to WebLogic Server Administration Scripting Shell

Type help() for help on available commands

Reading domain from /u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain
 
 
Please enter Node Manager password:  ********* <<< le mot de passe contenu dans le fichier Keepass de la bioinfo

Connecting to Node Manager ...
Successfully Connected to Node Manager.
Starting server ohs1 ...
Successfully started server ohs1 ...
Successfully disconnected from Node Manager.


Exiting WebLogic Scripting Tool.

Done
%%</konsole>

===== Arrêt de MURIN =====

Suivre la même démarche. A ceci prêt que :

  * Arrêt de l'instance Oracle depuis SQL*PLUS => ''SHUTDOWN IMMEDIATE''
  * Arrêt d'OHS => ''/u01/app/oracle/Middleware/Oracle_Home/user_projects/domains/base_domain/bin/stopComponent.sh ohs1''