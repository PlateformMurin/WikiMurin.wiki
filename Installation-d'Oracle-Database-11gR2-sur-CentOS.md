====== Installation d'Oracle Database 11gR2 sur CentOS =======

Le présent article détaille la mise en place de Oracle 11gR2 qui n'est utilisé actuellement que pour une application héritée du génotypage (MURIN) en environnement CentOS 6.

Il suppose :
  * un environnement CentOS 6.x totalement fonctionnel 
  * SELinux désactivé ou en mode //permissive// (voir ''/etc/selinux/config'')
  * que le pare-feu soit inactif (i.e. iptables sont vides et à « ACCEPT » comme stratégie par défaut)

<note tip>Il existe une astuce pour avoir un historique accessible avec les touches fléchées sous SQL*PLUS et RMAN: installer le paquet ''rlwrap'' disponible dans le dépôt ''epel'' (installer le paquet ''epel-release'' avant pour configurer ce dépôt). Une fois installé, lancer SQL*PLUS ou RAM au travers de ''rlwrap'' en fournissant à cette dernière commande ce que vous voulez utiliser =>  ex. ''rlwrap sqlplus''</note>

===== Installation des préquis Oracle =====

Voir aussi document Oracle => [[https://docs.oracle.com/cd/E11882_01/install.112/e24326/toc.htm#BHCCADGD|Database Quick Installation Guide (11gR2)]]
==== Paquets ====

Selon la documentation Oracle, le produit exige les paquets suivants :

  * binutils-2.20.51.0.2-5.11.el6 (x86_64)
  * compat-libcap1-1.10-1 (x86_64)
  * compat-libstdc++-33-3.2.3-69.el6 (x86_64)
  * compat-libstdc++-33-3.2.3-69.el6.i686
  * gcc-4.4.4-13.el6 (x86_64)
  * gcc-c++-4.4.4-13.el6 (x86_64)
  * glibc-2.12-1.7.el6 (i686)
  * glibc-2.12-1.7.el6 (x86_64)
  * glibc-devel-2.12-1.7.el6 (x86_64)
  * glibc-devel-2.12-1.7.el6.i686
  * ksh
  * libgcc-4.4.4-13.el6 (i686)
  * libgcc-4.4.4-13.el6 (x86_64)
  * libstdc++-4.4.4-13.el6 (x86_64)
  * libstdc++-4.4.4-13.el6.i686
  * libstdc++-devel-4.4.4-13.el6 (x86_64)
  * libstdc++-devel-4.4.4-13.el6.i686
  * libaio-0.3.107-10.el6 (x86_64)
  * libaio-0.3.107-10.el6.i686
  * libaio-devel-0.3.107-10.el6 (x86_64)
  * libaio-devel-0.3.107-10.el6.i686
  * make-3.81-19.el6
  * sysstat-9.0.4-11.el6 (x86_64)

<note important>Ces paquets sont plus récents anciens que ceux présents sous CentOS 6.8 (notammment) cela ne cause aucun problème pour la suite.</note>

  * Il faut donc installer comme suit((notez que les paquet ''-devel'' installent automatiquement le paquet correspondant au runtime par dépendance => ''libaio-devel'' installera ''libaio-devel'' ET ''libaio''. Notez aussi que ''libgcc'' fait partie des binaires de base du système.)):

<konsole root>**%%# yum -y install binutils compat-libstdc++-33 compat-libstdc++-33.i686 gcc-c++ glibc-devel glibc-devel.i686 libstdc++-devel libstdc++-devel.i686 libaio-devel libaio-devel.i686 ksh make%%**
Loaded plugins: fastestmirror, security
Setting up Install Process
Loading mirror speeds from cached hostfile
Package binutils-2.20.51.0.2-5.44.el6.x86_64 already installed and latest version
Resolving Dependencies
--> Running transaction check
---> Package compat-libstdc++-33.i686 0:3.2.3-69.el6 will be installed
--> Processing Dependency: libm.so.6 for package: compat-libstdc++-33-3.2.3-69.el6.i686
--> Processing Dependency: libgcc_s.so.1(GLIBC_2.0) for package: compat-libstdc++-33-3.2.3-69.el6.i686
--> Processing Dependency: libgcc_s.so.1(GCC_3.3) for package: compat-libstdc++-33-3.2.3-69.el6.i686
(....)
</konsole>

  * Ajouter également les paquets ''elfutils-devel'' 64 et 32 bits((Figurent dans liste des paquets vérifiés par l'installeur Oracle)) :

<konsole root>**%%# yum install elfutils-devel elfutils-devel.i686%%**
</konsole>



==== Paramètres noyau et limites de ressources ====

  * Editez le fichier ''/etc/sysctl.conf'' et ajoutez ceci à la fin (commentez les définitions pré-existantes) :

<file text /etc/sysctl.conf>
fs.aio-max-nr = 1048576
fs.file-max = 6815744
kernel.shmall = 2097152
kernel.shmmax = 536870912
kernel.shmmni = 4096
kernel.sem = 250 32000 100 128
net.ipv4.ip_local_port_range = 9000 65500
net.core.rmem_default = 262144
net.core.rmem_max = 4194304
net.core.wmem_default = 262144
net.core.wmem_max = 1048576
</file>

  * Appliquez.... 

<konsole root>**# systctl -p**
net.ipv4.ip_forward = 0
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.default.accept_source_route = 0
(...)
</konsole>

  * Vérifier que le pseudo-fichier ''/proc/sys/kernel/sem'' renvoie **exactement** les valeurs suivantes (normalement c'est le cas sur une CentOS 6.x brute d'installation) qui correspondent respectivement à ''semmsl'', ''semmns'', ''semopm'', ''semmni'' :

<konsole root>**# cat /proc/sys/kernel/sem**
250	32000	100	128
</konsole>

  * A présent il faut modifier certaines limites pour l'utilisateur ''oracle'', assurez-vous des limites pour ''nproc'',''nofile'' et ''stack'' suivantes :

<file text /etc/security/limits.d/90-nproc.conf>
oracle     soft    nproc     2047
oracle     hard    nproc     16384
</file>

<file test /etc/security/limits.conf>
oracle		soft 	nofile		1024
oracle		hard	nofile		65536
oracle		soft	stack		10240
oracle		hard	stack		32768
</file>

==== Création du compte Oracle et des groupes associés ====

  * Il faut créer les groupes ''oinstall'', ''dba'' et ''oper'' (les GIDs importent peut) :

<konsole root>**# groupadd oinstall
# groupadd dba
# groupadd oper**
</konsole>

  * A présent créer le compte Oracle en fournissant un shell **valide** (i.e. pas ''login''), ici BASH :

<konsole root>**# useradd -g oinstall -G dba,oper -s /bin/bash** 
</konsole>

  * S'impersonifier sous le compte ''oracle'' :

<konsole root>**# su - oracle**
</konsole>

  * Vérifier les limites //soft// et //hard// définies ci-avant (''-n'' => ''nofile'', ''-u'' => ''nproc'', ''-s'' => ''stack'') :

<konsole>**$ ulimit -Sn**
1024
**$ ulimit -Hn**
65536
**$ ulimit -Su**
2047
**$ ulimit -Hu**
16384
**$ ulimit -Ss**
10240
**$ ulimit -Hs**
32768
</konsole>

==== Création des emplacements ====

<note warning>Les répertoires ''/u01'' et ''/u02'' doivent être idéalement sur deux espaces physiques totalement différents et indépendants (i.e. grappes RAID différente, volumes SAN différents,...) et même séparé du reste du système d'exploitation idéalement. **NE JAMAIS UTILISER UN SYSTEME DE FICHIER COMME NFS OU CIFS  (!)**</note>

  * Répertoire principal :

<konsole root>**# mkdir -p /u01/app
# chown oracle:oinstall /u01/app**
</konsole>

  * Répertoire qui contiendra la FRA, les REDO logs, les sauvegardes RMAN, etc :

<konsole root>**# mkdir -p /u02/app
# chown oracle:oinstall /u01/app**
</konsole>

==== Récupération des archives d'installation et installation des paquets X11 ====

<note tip>Conservez les archives d'installation, avec le temps Oracle rendra inaccessible 11gR2....</note>
<note warning>Assurez-vous d'avoir mis //-X// sur votre ligne de commande SSH pour vous connecter au serveur qui hébergera la base de données Oracle, l'installeur est une application graphique....</note>

  * Téléchargez chez Oracle les archives ZIP pour Oracle Database 11gR2 et Oracle WebTier 11
  * Placez ensuite les archives dans ''/u01'' et décompressez-les  :

<konsole root>**# cd /u01
# unzip linux.x64_11gR2_database_1of2.zip
# unzip linux.x64_11gR2_database_1of2.zip**
</konsole>

  * Le programme d'installation étant une application graphique (à moins que le serveur ne dispose déjà d'un environnement X11), il faut installer le paquet ''xorg-x11-xauth''((accessoirement installer ''xeyes'' est aussi une bonne idée !)) et ''xorg-x11-utils''((Inclus ''/usr/bin/xdpyinfo'' dont l'installeur d'Oracle se sert))

<konsole root>**# yum install -y xorg-x11-xauth xorg-x11-utils**
</konsole>

  * Examinez ensuite la valeur de la variable shell ''DISPLAY'' et intéressez-vous à ce qui suit ''localhost'' (ici **:10**) :

<konsole root>**# echo $DISPLAY**
localhost:10.0
</konsole>

  * Listez ensuite les //magic cookies// X11 de l'utilisateur courant (root) et ne gardez que celui qui correspond au **même nombre** que précédemment (ici « 10 » donc), normalement il ne devrait y en avoir qu'un seul :

<konsole root>**# xauth list | grep :10**
ls944.genome.ulaval.ca/unix:10  MIT-MAGIC-COOKIE-1  33111e11ff065fad9b1d398683230e72
</konsole>

  * S'imprersonifier comme utilisateur ''oracle'' :

<konsole root>**# su - oracle**
</konsole>

  * Ajouter le //magic cookies// X11 au fichier ''~/.Xauthority'' de l'utilisateur ''oracle'' en copiant/collant la définition **complète**, ne tenez pas compte du message renvoyé car il signifie simplement que le fichier vient d'être créé :

<konsole user>**$ xauth add ls944.genome.ulaval.ca/unix:10  MIT-MAGIC-COOKIE-1  33111e11ff065fad9b1d398683230e72**
%%xauth:  file /home/oracle/.Xauthority does not exist%%
</konsole>

  * Définissez ensuite la variable shell ''DISPLAY'' à exactement la même valeur que celle notée ci-avant pour le compte ''root'' : 

<konsole>%%$ export DISPLAY=localhost:10.0%%
</konsole>

  * Petit test sympathique avant de passer : vous devriez être en mesure de lancez un ''xeyes'' et même de le faire loucher ;-)

===== Lancement de l'installeur Oracle et installation =====

<note tip>Si l'installeur se plaint avec un message //Could not execute auto check for display colors using command /usr/bin/xdpyinfo// installez le paquet ''xorg-x11-utils''.</note>

  * A présent lancez l'installeur d'Oracle, les références d'écran le sont à titre purement indicatif, adaptez à votre cas notamment le SID et le //global name// de la base de données qui doivent  être absolument uniques.

<konsole>**$ /u01/database/runInstaller**
%%Starting Oracle Universal Installer...

Checking Temp space: must be greater than 120 MB.   Actual 3690 MB    Passed
Checking swap space: must be greater than 150 MB.   Actual 4095 MB    Passed
Checking monitor: must be configured to display at least 256 colors.    Actual 16777216    Passed
Preparing to launch Oracle Universal Installer from /tmp/OraInstall2017-02-17_05-54-36PM. Please wait ...%%
</konsole>

===== Tâches de post-installation =====

==== Adaptation du fichier bash_profile ====

Editer le fichier ''~/.bash_profile'' de l'utilisateur ''oracle'' et ajouter ceci à la fin (remplacez le SID par ce que vous avez mis lors de l'installation) :

<file bash ~/.bash_profile>
# Oracle

export ORACLE_SID=orcltest
export ORAENV_ASK=NO
. /usr/local/bin/oraenv

# Autostart du listener par dbstart...
export ORACLE_HOME_LISTENER=${ORACLE_HOME}
export ORACLE_HOME_LISTNER=${ORACLE_HOME}
</file>

