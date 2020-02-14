====== Installation d'Oracle Database 12c sur CentOS ======

La présente procédure détaille comme installer une instance de base de données Oracle sur un serveur CentOS (6 ou 7) et est un travail dérivé de la documentation Oracle située sur https://docs.oracle.com/database/121/LADBI .Il est assumé que le serveur est entièrement fonctionnel. 

<note warning>//CentOS// bien qu'étant une simple démarque de //Red Hat Enterprise Linux// n'est cependant pas une plateforme supportée par Oracle...</note>


Noter qu'il s'agit ici d'une installation au travers du système de fichiers du système de fichiers du système d'exploitation (Oracle ASM n'est pas utilisé). Il aussi assumé ici que les fichiers de la base de données Oracle seront placés sous une abrorescence standard Oracle (i.e. ''/u01/app''), il est recommendé que cette arborescence se situe sur une partition physique séparée.

===== Préparation =====

==== Paquets logiciels ====

  * Assurez-vous d'avoir les paquets suivants d'installés (et leur dépendances) :
    * binutils
    * compat-libcap1
    * compat-libstdc++-33 (i686 et x86_64)
    * gcc
    * gcc-c++
    * glibc-devel (i686 et x86_64)
    * ksh
    * libaio-devel (i686 et x86_64)
    * libstdc++-devel (i686 et x86_64)
    * libXi (i686 et x86_64)
    * libXtst (i686 et x86_64)
    * make
    * sysstat
    * xorg-x11-utils
    * zlib-devel

<konsole root>**# yum install binutils compat-libcap1 compat-libstdc++-33 gcc gcc-c++  glibc-devel.i686  glibc-devel libaio-devel  libaio-devel.i686 ksh libstdc++-devel libstdc++-devel.i686 libXi libXtst make sysstat xorg-x11-utils zlib-devel**
Loaded plugins: fastestmirror
Loading mirror speeds from cached hostfile
Package binutils-2.23.52.0.1-55.el7.x86_64 already installed and latest version
Package 1:make-3.82-21.el7.x86_64 already installed and latest version
</konsole>
==== Compte et groupe applicatifs ====

<note important>Oracle recommande un compte applicatif par silo de base de données. Ici le compte applicatif se nomme tout simplement ''oracle''. dans le cas de plusieurs intances une suggestion est d'utilier ''oradb01'', ''oradb02'',etc.</note>

  * Créer les groupes pour l'utilisateur ''oracle'' qui sont ''oinstall'', ''dba'' et ''oper'' (les GID importent peu) :

<konsole root>**# groupadd oinstall
# groupadd dba
# groupadd oper**
</konsole>

  * Créer le compte ''oracle'' (l'UID utilisée importe peu) 

<konsole root>**# userseradd oracle -g oinstall -G dba,oper -s /bin/bash -c 'Compte DBA Oracle'**
</konsole>

==== Ajustement du fichier /etc/sysctl.conf ====

  * Editez le fichier ''/etc/sysctl.d/oracle.conf'' pour y ajouter les définitions suivantes :

<file text /etc/sysctl.d/oracle.conf>
fs.file-max = 6815744
kernel.sem = 250 32000 100 128
kernel.shmmni = 4096
kernel.shmall = 1073741824
kernel.shmmax = 4398046511104
net.core.rmem_default = 262144
net.core.rmem_max = 4194304
net.core.wmem_default = 262144
net.core.wmem_max = 1048576
fs.aio-max-nr = 1048576
net.ipv4.ip_local_port_range = 9000 65500
</file>

  * Prise en compte par le noyau :

<konsole root>**# sysctl -p /etc/sysctl.d/oracle.conf**</konsole>

==== Ajustement des limites de nombre de processus / nombre de fichiers ouverts (CentOS 6) ====

  * Editez le fichier ''/etc/security/limits.d/90-nproc.conf'' et ajoutez la limite pour l'utilisateur ''oracle'' à la fin :

<file text /etc/security/limits.d/90-nproc.conf>
oracle     soft    nproc     4096
</file>

  * Dans le fichier ''/etc/security/limits.conf'' ajoutez :

<file text /etc/security/limits.conf>
oracle          soft    nofile         65536
oracle          hard    nofile         65536
</file>

  * **Rédémarrez ensuite le serveur**

  * Rouvrez ensuite une session comme  utilisateur ''oracle'' et vérifiez que les limites soient bien prises en compte :

<konsole>**$ ulimit -a**
core file size          (blocks, -c) 0
data seg size           (kbytes, -d) unlimited
scheduling priority             (-e) 0
file size               (blocks, -f) unlimited
pending signals                 (-i) 63430
max locked memory       (kbytes, -l) 64
max memory size         (kbytes, -m) unlimited
open files                      (-n) 65536
pipe size            (512 bytes, -p) 8
POSIX message queues     (bytes, -q) 819200
real-time priority              (-r) 0
stack size              (kbytes, -s) 10240
cpu time               (seconds, -t) unlimited
max user processes              (-u) 4096
virtual memory          (kbytes, -v) unlimited
file locks                      (-x) unlimited
</konsole>

==== Désactivation des transparent huge pages (CentOS 6) ====

  * Désactivez (effet immédiat) le support des //transparent hugepages// :

<konsole root>**# echo never > /sys/kernel/mm/transparent_hugepage/enabled**</konsole>

   * A présent il faut ajouter ce paramètre à la configuration de GRUB. Pour faire (et s'éviter une édition manuelle de ''grub.conf'') :

<konsole root>**%%# grubby --update-kernel=ALL --args="`cat /proc/cmdline` transparent_hugepage=never"%%**
</konsole>


==== Désactivation des transparent huge pages (CentOS 7) ====

  * Désactivez (effet immédiat) le support des //transparent hugepages// :

<konsole root>**# echo never > /sys/kernel/mm/transparent_hugepage/enabled**</konsole>

  * Editez le fichier ''/etc/sysconfig/grub'' et assurez-vous que la ligne ''GRUB_CMDLINE_LINUX'' mentionne '' transparent_hugepage=never'' :

<file text /etc/sysconfig/grub>
GRUB_CMDLINE_LINUX="rd.lvm.lv=centos_ls6/root rd.lvm.lv=centos_ls6/swap rhgb quiet transparent_hugepage=never"
</file>

  * Regénérez le fichier de configuration de GRUB :

<konsole root>**# grub2-mkconfig -o /boot/grub2/grub.cfg**
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-3.10.0-327.13.1.el7.x86_64
Found initrd image: /boot/initramfs-3.10.0-327.13.1.el7.x86_64.img
(...)
</konsole>
==== Arborescence Oracle et accès ====

  * Créer ''/u01/apps/oracle'' et ''/u01/apps/oraInventory'' :

<konsole root>**# mkdir -p /u01/apps/oracle
# mkdir -p /u01/apps/oraInventory**
</konsole>

  * Ajuster l'utilisateur / groupe propriétaire : 

<konsole root>**# chown -Rv oracle:oinstall /u01/apps
# chown -Rv oracle:oinstall /u01/app/oraInventory**</konsole>


===== Installation d'Oracle database 12c =====

Il est assumé ici :

  * Qu'Oracle database est installé sur une structure de répertoire conforme à la //Oracle Flexible Architecture// (OFA)
  * Que la //Fast Recovery Area// est dans le répertoire d'installation 


==== Décompression des archives ====

  * Assurez-vous d'avoir ouvert votre session SSH avec le support du reroutage X11 (''ssh -Y ...'' ou ''ssh -X ...''), vérifiez en lançant un ''xclock'' ou un ''xeyes'' ;

  * Oracle database est téléchargeable chez Oracle sous la forme de deux archives ZIP qu'il vous faut copier sur le serveur, les mettre dans un répertoire de travail comme ''/tmp'' :

<konsole root>**cd /tmp**
**# unzip -x V38500-01_1of2.zip**
%%  inflating: database/welcome.html   
  inflating: database/response/db_install.rsp  
  inflating: database/response/netca.rsp%%
(...)
**# unzip -x V38500-01_2of2.zip**
%%  inflating: database/install/.oui
  inflating: database/stage/Components/oracle.rdbms.install.seeddb/12.1.0.1.0/1/DataFiles/filegroup2.jar  
  inflating: database/stage/Components/oracle.rdbms.install.seeddb/12.1.0.1.0/1/DataFiles/Expanded/filegroup1/pdbseed.dfb%%
(...)
</konsole>
==== Ajout du X11 magic cookie au fichier ~/.Xauthority ====

<note important>Il vous faudra faire cette opération à chaque ouverture de session SSH sur le serveur Oracle</note>

Prélablement au lancement d'Oracle Universal Installer, il faut ajouter le X11 magic cookie au fichier  ''.Xauthority'' du compte ''oracle''. Pour ce faire :

  * Examiner la valeur de la variable $DISPLAY, vu qu'il s'agit d'une session SSH avec //X11 Forwarding//, la valeur de ce cette dernière typiquement sera typiquement 'localhost:' suivi d'un numéro, prenez-le en note :

<konsole root>**# echo $DISPLAY**
localhost:10.0
</konsole>

  * Listez ensuite les cookies X11, vous en trouverez un dont le numéro (qui suit ''unix:'') correspond au même numéro que celui que vous venez de noter. Copiez **toute la ligne** : 
<konsole root>**# xauth list**
ls6.genome.ulaval.ca/unix:10  MIT-MAGIC-COOKIE-1  552295e1325fb7fa8382b19ba503b5272664f40dd67f0f413133d44b46b8243dc984ed2b99c299401b3082c6ece630fe493e34e826d5453b215493110354caaf
</konsole>

  * Prenez l'identité du compte de l'instance Oracle et ajouter le cookie (collez toute la ligne, ne vous inquiétez pas du message au sujet du fichier ''.Xauthority'') :
<konsole root>**# su - oracle**
**$ xauth add ls6.genome.ulaval.ca/unix:10  MIT-MAGIC-COOKIE-1  552295e1325fb7fa8382b19ba503b5272664f40dd67f0f413133d44b46b8243dc984ed2b99c299401b3082c6ece630fe493e34e826d5453b215493110354caaf **
xauth:  file /home/oracle/.Xauthority does not exist
</konsole>

  * exportez ensuite la variable ''$DISPLAY'' en lui donnant la même valeur que celle de la session de l'utilisateur ''root'' :

<konsole user>**$ export DISPLAY=localhost:10**</konsole>

  * Vérifiez en lancant ''xclock'' ou ''xeyes'' que quelque chose s'affiche.



==== Installation de l'instance Oracle et création de la base de données ====

<note important>Sous CentOS 7, une erreur se produit lors de la re-liaison (relinking) des binaires Oracle, les étapes pour résoudre ce problème sont détaillées à la section suivante. Sous CentOS 6, l'erreur ne se produit pas.</note>

  * Lancez //Oracle Universal Installer//
<konsole user>**$ /tmp/runInstaller**
Starting Oracle Universal Installer...
Checking Temp space: must be greater than 500 MB.   Actual 21930 MB    Passed
Checking swap space: must be greater than 150 MB.   Actual 2043 MB    Passed
(...)
</konsole>

  * **Configure security updates** : Dans le cas d'un serveur de développement, décochez //I wish to receive security updates via My Oracle Support// (pour un serveur Oracle de production entrez vos informations de connexion au support Oracle), une erreur indiquant que l'addresse e-mail n'a pas été spécifiée sera affichée, cliquez sur le bouton //Yes// :
{{ :installationtechno:installation_oracle_12c_01.png?nolink |}}
  * **Software updates** : Dans le cas d'un serveur de développement, sélectionnez la dernière option qui est //Skip softwares updates// pour un serveur de productions optez pour le premier choix qui est //My Oracle Support credentials for download// et entrez vos informations de connexion au support Oracle. Il est tout à fait normal à ce stade d'avoir l'erreur //INS-13001//, cliquez sur le bouton //Yes// :
{{ :installationtechno:installation_oracle_12c_02.png?nolink |}}
  * **Installation Option** : Optez pour le premier choix qui est //Create and configure a database// qui lancera automatiquement Oracle dbci :
{{ :installationtechno:installation_oracle_12c_03.png?nolink |}}
  * **System Class** : Optez pour le second choix qui est //Server class// :
{{ :installationtechno:installation_oracle_12c_04.png?nolink |}}
  * **Grid Installation Options** : Optez pour le premier choix qui est //Single instance database installation// (nous n'utilisons pas de cluster Oracle RAC) :
{{ :installationtechno:installation_oracle_12c_05.png?nolink |}}
  * **Install Type** :  Optez pour le premier choix qui est //Typical install// :
{{ :installationtechno:installation_oracle_12c_06.png?nolink |}}
  * **Typical Installation** : Vérifiez que les informations soient similaires à celles-ci dessous, attention le //Global database name// doit être un nom unique((Aucun rapport avec un nom DNS ! Il n'a d'ailleurs pas besoin d'être résoluble au travers d'un serveur de nom)). Nous avons opté ici pour une base de données //multi-tenant// (caractéristique propre à Oracle 12c), donc //Create as Container database// est coché.
{{ :installationtechno:installation_oracle_12c_07.png?nolink |}}
  * **Create Inventory** : Acceptez les choix par défaut :
{{ :installationtechno:installation_oracle_12c_08.png?nolink |}}
  * **Summary** : Cliquez simplement sur le bouton //Install//
{{ :installationtechno:installation_oracle_12c_09.png?nolink |}}
  * L'installation débute.... :
{{ :installationtechno:installation_oracle_12c_10.png?nolink |}}

  * Au niveau de l'étape //Execute Root Scripts//, Oracle Universal Installer vous demandera d'exécuter deux scripts (vous devez le faire en étant **root**) dont il vous mentionnera le chemin. Exécutez les deux scripts et cliquez ensuite sur //OK// (vous pouvez faire un copier/coller depuis la boîte de dialogue), dans le cas du second script acceptez les choix par défaut :

{{ :installationtechno:installation_oracle_12c_12.png?nolink |}}

<konsole root>**# /u01/app/oraInventory/orainstRoot.sh**
Changing permissions of /u01/app/oraInventory.
Adding read,write permissions for group.
(...)
**# /u01/app/oradb01/product/12.1.0.2/db_1/root.sh**
%%Performing root user operation for Oracle 12c 
The following environment variables are set as:
    ORACLE_OWNER= oradb01
    ORACLE_HOME=  /u01/app/oradb01/product/12.1.0.2/db_1
Enter the full pathname of the local bin directory: [/usr/local/bin]: 
   Copying dbhome to /usr/local/bin ...%%
(...)
</konsole>

  * Laissez ensuite le reste du processus d'installation se dérouler, Oracle Database Configuration Assistant sera lancé et va créer automatiquement la base de données :
{{ :installationtechno:installation_oracle_12c_13.png?nolink |}}

  * Le processus d'installation se termine normalement sans erreur au bout de quelques minutes, Cliquez sur //OK// pour terminer Oracle Database Configuration Assistant :
{{ :installationtechno:installation_oracle_12c_14.png?nolink |}}

  * Terminer Oracle Universal Installer en cliquant sur //Close// :
{{ :installationtechno:installation_oracle_12c_15.png?nolink |}}

==== Correction de l'erreur à l'édition de liens (CentOS 7) ====

<note warning>Cette section est spécifique à CentOS 7.x, le problème ne se produit pas sous CentOS 6.x</note>


  * Lorsque le  processus d'installation atteint l'étape //Link binaries//, il se produit l'erreur suivante :
{{ :installationtechno:installation_oracle_12c_11.png?nolink |}}
  * Ouvrez un autre terminal et prenez l'identité ''oracle''

<konsole root>**# su - oracle**</konsole>

  * Allez dans le répertoire que vous avez spécifié comme $ORACLE_HOME de l'instance Oracle :

<konsole>**$ cd /u01/app/oracle/product/12.2.0/dbhome_1**
</konsole>


  * Supprimez tout ce qui se trouve dans ''lib/stubs/*''
<konsole user>**$ rm -rf lib/stubs/* **</konsole>

  * Faites une copie de sauvegarde des fichiers ''rdbms/lib/env_rdbms.mk'' et ''ctx/lib/env_ctx.mk'' (ici dans le répertoire ''/tmp'') :

<konsole user>**$ cp rdbms/lib/env_rdbms.mk ctx/lib/env_ctx.mk /tmp**</konsole>

  * Editez ensuite le fichier ''rdbms/lib/env_rdbms.mk''. Assurez-vous que les lignes soient comme celles ci-dessous (les numéros de lignes dans le fichiers ont été ajoutés comme commentaires) :
<file text $ORACLE_HOME/rdbms/lib/env_rdbms.mk>
# Ligne 176
LINKTTLIBS=$(LLIBCLNTSH) $(ORACLETTLIBS) $(LINKLDLIBS) -lons

# Lignes 279 et 280
LINK=$(FORT_CMD) $(PURECMDS) $(ORALD) $(LDFLAGS) $(COMPSOBJS) -Wl,--no-as-needed
LINK32=$(FORT_CMD) $(PURECMDS) $(ORALD) $(LDFLAGS32) $(COMPSOBJS) -Wl,--no-as-needed

# Lignes 3041 et 3042
TG4PWD_LINKLINE= $(LINK) $(OPT) $(TG4PWDMAI) \
        $(LLIBTHREAD) $(LLIBCLNTSH) $(LINKLDLIBS) -lnnz12
</file>

  * Editez ensuite le fichier ''ctx/lib/env_ctx.mk''. Assurez-vous que les lignes soient comme celles ci-dessous (les numéros de lignes dans le fichiers ont été ajoutés comme commentaires) :

<file text $ORACLE_HOME/rdbms/lib/env_ctx.mk>
# Ligne 156
LINK=$(LDCCOM) --Wl,--no-as-needed
</file>

  * Dans la fenêtre de message d'erreur d'erreur Oracle cliquez sur le bouton //Retry// et tout devrait se dérouler à présent sans erreur pour ce qui est de la réédition des liens des binaires Oracle

===== Et ensuite.... =====

==== Ajustement du ficher ~/,bash_profile pour le compte oracle ====

  * Ajouter les lignes suivante au fichier 

<file bash /home/oracle/.bash_profile>
ORACLE_SID=le_SID_utilisé_pour_linstallation
ORAENV_ASK=NO
. /usr/local/bin/oraenv
</file>

  * rechargez le fichier ''.bash_profile'' :

<konsole>**$ . ~/.bash_profile**
The Oracle base has been set to /u01/app/oracle
</konsole>

==== Première connexion comme SYSDBA ====
<note warning>Tout compte système (''/etc/password'', LDAP...) appartenant au groupe système mis pour //OSDBA Group// (voir capture d'écran de l'étape //Typical Installation//) peut se connecter comme rôle SYSDBA à l'instance Oracle sans avoir à être déclaré dans les comptes Oracle et sans mot de passe.</note>

  * A ce stade vous devriez être en mesure de vous connecter en tant que SYSDBA :

<konsole user>**$ sqlplus / AS SYSDBA**
%%
SQL*Plus: Release 12.2.0.1.0 Production on Fri Mar 17 13:48:57 2017

Copyright (c) 1982, 2016, Oracle.  All rights reserved.


Connected to:
Oracle Database 12c Enterprise Edition Release 12.2.0.1.0 - 64bit Production
SQL>%%
</konsole>

 