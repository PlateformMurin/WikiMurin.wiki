====== Cookbook Oracle 12c ======

<note tip>La présente section donne quelques commandes courantes parmis des milliers d'autres. Se référer au //Guide de l'Administrateur Oracle 12c// => https://docs.oracle.com/database/121/ADMIN/toc.htm</note>

===== Commandes relatives aux « Pluggable Databases » PDB =====

==== Démarrage / arrêt / statut des PDBs ====

<note important>Les PDB ne s'ouvrent pas automatiquement au démarrage de l'instance Oracle, vous devez les monter / ouvrir manuellement ou faire un trigger ON DATABASE START, voir https://oracle-base.com/articles/12c/multitenant-startup-and-shutdown-cdb-and-pdb-12cr1</note>

  * Liste des PDBs **(depuis CDB seulement)** : ''SELECT * FROM DBA_PDBS;''
  * Status des PDBs **(depuis CDB seulement)** : ''SELECT * FROM v$PDBS;''
  * Ouvrir une PDB (mountage+accès utilisateur) : ''ALTER PLUGGABLE DATABASE lapdb OPEN;''
  * Ouvrir toutes les PDBs (mountage+accès utilisateur) : ''ALTER PLUGGABLE DATABASE ALL OPEN;''
  * Fermeture (immédiate) d'une PDB : ''ALTER PLUGGABLE DATABASE lapdb CLOSE IMMEDIATE;''
  * Fermeture (immédiate) de toutes les PDB : ''ALTER PLUGGABLE DATABASE ALL CLOSE IMMEDIATE;''
  * Sauvegarde l'état d'ouverture des PDB((Permet de remettre la PDB dans le même état de montage/ouverture entre les démarrages de l'instance Oracle)) (à partir du patchset 12.0.1.2)  :  ''ALTER PLUGGABLE DATABASE lapdb SAVE STATE;'' (et ''ALTER PLUGGABLE DATABASE lapdb DISCARD STATE;'' pour l'inverse)
  * 
==== Navigation entre PDB ====

  * Voir le container courant : ''SELECT SYS_CONTEXT ('USERENV', 'CON_NAME') FROM DUAL;''
  * Changer de conteneur : ''ALTER SESSION SET CONTAINER=leconteneur''
  * Revenir au CDB :  ''ALTER SESSION SET CONTAINER=CDB$ROOT''
===== Listeners =====

  * Reconfiguration : ''netca''
  * 

===== Utilisateurs =====

==== Création d'utilisateurs ====

<note important>Sous une base de données crée en //multi-tenant//, les utilisateurs se créent localement par PDB ou peuvent de se définir communément à tous les PDBs **auquel cas vous devez le créer au niveau de la BD conteneur en préfixant l'identifiant du compte utilisateur de ''c##''**. Si Vous tentez de créer un compte utilisateur au niveau de la BD conteneur sans préfixage => Erreur ORA-65096.</note>

  * Cas d'une base //multi-tenant//, l'utilisateur est ici //scott// et son mot de passe //tiger// :
    * Utilisateur commun à toutes les PDBs: ''CREATE USER c##scott IDENTIFIED BY tiger CONTAINER=ALL''
    * Utilisateur local à une PDB (PDB courante) : ''CREATE USER scott IDENTIFIED BY tiger CONTAINER=CURRENT''
  * Cas d'une base classique (i.e. non //multi-tenant//) : ''CREATE USER scott IDENTIFIED BY tiger''

<note warning>Attention, Oracle ne recommande plus d'octroyer les rôles ''CONNECT'', ''RESOURCE'' (création de tables, vues, triggers, etc) et ''DBA'' (administratif), il faut sous 12c créer un rôle et l'octroyer au comptes utilisateur. Ces rôles n'existent que pour compatibilité ascendente avec les versions antérieures.</note>



==== Liste des utilisateurs ====

  * Tous les utilisateurs => ''SELECT * FROM DBA_USERS''
  * Utilisateur de la session en cours => ''SELECT * FROM DBA_USERS''

==== Changement du mot de passe d'un utilisateur ====

''ALTER login_utilisateur IDENTIFIED BY nouveau_mot_de_passe''

==== Gestion des rôles ====

  * Liste des rôles des utilisateurs => ''SELECT * FROM DBA_ROLE_PRIVS''
  * Ajout d'un rôle à un utilisateur : ''GRANT le_role TO compte_utilisateur''
  * Suppression de rôles : ''REVOKE le_role1,le_rol2e,le_rôle3 FROM compte_utilisateur''

===== Journaux Oracle =====

==== Consultation du journal d'alerte ====
  * Passer sous le compte de l'utilisateur Oracle => ''su - oradb01''
  * Lancez ''adrcli''
  * Dans ''adrcli'' faire un ''show homes'' et faire un ''set home'' avec la ligne qui contient ''rdbms'' dans le nom de chemin. Exemple:

<konsole>
**adrci> show homes;**
%%ADR Homes: 
diag/rdbms/cdb1/cdb1
diag/clients/user_oradb01/host_938551231_80
diag/tnslsnr/vls6/listener
diag/tnslsnr/vls6/cdb1_lstnr
diag/tnslsnr/vls6/cdb1_listener
show homes;
ADR Homes: 
diag/rdbms/cdb1/cdb1
diag/clients/user_oradb01/host_938551231_80
diag/tnslsnr/vls6/listener
diag/tnslsnr/vls6/cdb1_lstnr
diag/tnslsnr/vls6/cdb1_listener

adrci> set home diag/rdbms/cdb1/cdb1%%
</konsole>

  * Pour voir les 100 dernières lignes du journal => ''show alert -tail 100''


==== Purge des journaux ====

  * Passer sous le compte de l'utilisateur Oracle => ''su - oradb01''
  * Lancez ''adrcli''
  * Dans ''adrcli'' faire un ''show homes'' et faire un ''set home'' avec la ligne qui contient ''rdbms'' dans le nom de chemin. Exemple:

<konsole>
**adrci> show homes;**
%%ADR Homes: 
diag/rdbms/cdb1/cdb1
diag/clients/user_oradb01/host_938551231_80
diag/tnslsnr/vls6/listener
diag/tnslsnr/vls6/cdb1_lstnr
diag/tnslsnr/vls6/cdb1_listener
show homes;
ADR Homes: 
diag/rdbms/cdb1/cdb1
diag/clients/user_oradb01/host_938551231_80
diag/tnslsnr/vls6/listener
diag/tnslsnr/vls6/cdb1_lstnr
diag/tnslsnr/vls6/cdb1_listener

adrci> set home diag/rdbms/cdb1/cdb1%%
</konsole>

  * Voir les politiques de rétentions => ''show control;'' (temps exprimé en heures)
    * SHORTP_POLICY => durée de vie courte (core dumps, alertes, etc. ), par défaut 720h (30 jours)
    * LONGP_POLICY => durée de vie longue (incidents, etc.), par défaut 8760h (365 jours)
  * purge des journaux avec les durées de vie par défaut => ''purge''
  * purge d'un journal journal (ici des alertes((pour les traces remplacez par TRACE))) avec suppression de tout ce qui est plus ancien que X minutes (ici 10080 minutes soit 7 jours) => ''purge -age 10080 -type ALERT;'' 



===== Erreurs courantes =====

^ Erreur ^ Cause ^ Correction ^
| ORA-65096 - invalid common user or role name | Tentative de création d'un utilisateur dans la BD conteneur sans préfixage ''c##' | Préfixez le compte ou créez-le localement au PDB. Voir :\\  * http://www.dba-oracle.com/t_ora_65096_create_user_12c_without_c_prefix.htm\\  *http://www.dba-oracle.com/t_multi_tenant_local_common_users.htm |