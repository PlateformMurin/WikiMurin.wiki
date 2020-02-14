====== Renouvellement certificat X.509 OHS machine sequences ======

Cet article explique comment renouveler le certificat X.509 du serveur Web OHS (//Oracle HTTP Server//) situé sur la machine **sequences.ulaval.ca** (formellement ls43.genome.ulaval.ca). Noter que **seul OHS est actif sur sequences** et vous n'avez aucune intervention à faire au niveau serveur Apache venant avec le système d'exploitation du serveur.

A la différence du module SSL/TLS d'Apache mod_ssl, la gestion des certificats sous OHS se fait sous la forme d'un fichier PKCS#12 nommé ''ewallet.p12'' situé dans un répertoire((ce répertoire correspond exactement au concept de //wallet// dans la documentation Oracle)). ''ewallet.p12'' contient notamment :
  * Une clé privée qui sera associée au Certificate Request de l'instance OHS;
  * Le certificate request (CSR) de l'instance OHS (peut ne pas être présent, il est cependant recommandé de le laisser dans le //wallet// pour faciliter les renouvellements) ;
  * Le certificat X.509 ((CSR d'entité finale signé par une CA)) de l'instance OHS ;
  * Les certificat la CA intermédiaire ayant signé le CSR de l'instance OHS ;
  * Tous les certificats des CA de la chaine de signature du CSR **incluant la CA racine** ;

A titre indicatif, la configuration SSL/TLS d'OHS fait directement référence au //wallet// et donc répertoire contenant le fichier ''ewallet.p12'' :

<file text /home/oracle/Middleware/Oracle_WT1/instances/murin/config/OHS/ohs1/ssl.conf>
(...)
   #Path to the wallet
   SSLWallet file:/home/oracle/wallets
(...)
</file>

Il existe deux possibilités pour la manipulation de //wallets// sur la machine sequences :
  - //Oracle Wallet Manager// (OWM) qui est une application graphique (serveur X11 requis sur votre poste de travail), approche que nous allons utiliser ici ;
  - l'outil en ligne de commande ''orapki'' ;

<note important>Tous les mots de passe nécessaires sont dans le fichier KeePass de la bioinfo.</note>

===== Renouvellement du certificat avec OWM =====
==== Extraction du certificate request (CSR) et envoi de la demande ====

  * Ouvrez une session SSH sous le compte **oracle** sur sequences/ls43 (n'oubliez pas l'option ''-X'' !) et lancez OWM:
  * 
<konsole user>**$ ssh -l oracle ls43.genome.ulaval.ca -X
$ owm**</konsole>

  * A partir d'OWM, ouvrez le //wallet// ''/home/oracle/wallets'' en vous servant soit du 2e bouton en partant du haut de la barre d'outils ou par le menu //Wallet// => //Open...//
{{:exploitationtechno:renouv_cert_sequences_e1.png?300|}}

  * Dans la fenêtre de sélection, choisissez le dossier ''/home/oracle/wallets'' (vous pouvez entrer le chemin directement au nivau de la zone //Directory//).
{{:exploitationtechno:renouv_cert_sequences_e2.png?300|}}

  * OWM vous demande le mot de passe du //wallet// ''/home/oracle/wallets'' (est dans le KeePass de la bioinfo)((Bien que le wallet ait été crée en autologin, OWM assume que vous allez faire des modifications)), entrez-le ;
{{:exploitationtechno:renouv_cert_sequences_e3.png?300|}}

  * Au bout de quelques secondes le contenu du //wallet// est présenté, notez que sous //Trusted certificates// se trouvent les certificats X.509 de la CA intermédiaire qui va signer notre CSR, ceux des CA intermédiaires de rang supérieur ainsi que celui de la CA racine (il est possible que certains de ces certificats doivent être mis à jour, voir plus loin) :
{{:exploitationtechno:renouv_cert_sequences_e4.png?300|}}

<note>L'interface n'est pas très intuitive à cet égard mais le CSR en tant que tel n'est pas affiché car « superposé » au certificat (« Certificate: %%[Ready]%% »). Cela sera démontré plus loin.</note>

  * Sélectionnez l'élement //Certificate// (situé juste sous //Wallet//), remarquez que ses détails sont affichés dans la partie droite de la fenêtre d'OWM
{{:exploitationtechno:renouv_cert_sequences_e5.png?300|}}

  * Faites clic-droit et dans le menu contextuel choisissez « Remove user certificate » (alternative: menu //Operations// => //Remove user certificate//), une confirmation vous sera demandée, confirmez avec le bouton //Yes// :
{{:exploitationtechno:renouv_cert_sequences_e6.png?300|}}

  * Au bout de quelques secondes le certificat sera supprimé du //wallet// et vous devriez voir apparaître la mention « Certificate: %%[Requested]%% » au lieu de «  Certificate: %%[Ready]%% » dans la partie gauche de la fenêtre d'OWM, ceci indique la présence d'un CSR dans le //wallet//
{{:exploitationtechno:renouv_cert_sequences_e7.png?300|}}
<note important>L’absence de mention « Certificate: %%[Requested]%% » signifie que le CSR a été retiré du //wallet// et qu'il va vous falloir le générer de nouveau. Le processus est expliqué plus loin.</note>

  * Sélectionnez de nouveau l'élement //Certificate// (situé juste sous //Wallet//), remarquez que les détails du CSR sont présentés :
{{:exploitationtechno:renouv_cert_sequences_e8.png?300|}}

  * A présent il va vous falloir exporter le le CSR pour le faire parvenir à la DTI de l'Université Laval afin qu'elle le signe et vous envoie ainsi en retour un certificat X.509. Vous avez plusieurs possibilités pour exporter le CSR :
    * Vous copiez (<key>C-%%C%%</key>) tout ce qui entre ''%%-----BEGIN NEW CERTIFICATE REQUEST-----%%'' et ''%%-----END NEW CERTIFICATE REQUEST-----%%'' **en incluant ces deux lignes** et vous collez (<key>C-V</key>) le tout **sans effectuer de reformatage** dans un fichier texte brut que vous attachez à votre message de demande de signature de CSR. Il n'est pas recommandé de coller le texte directement dans votre message de demande car la transmission de votre message de demande pouvant modifier la forme du texte.
    * Vous faites un clic droit sur l'élement //Certificate// et dans le menu contextuel qui s'affiche, choisissez « Export certificate request... »  (alternative menu //Operations// => //Export certificate request...// ), puis sauvegardez le CSR dans un répertoire de travail sur sequences pour ensuite le rapatrier sur votre poste de travail ;
  * Quelque soit le cheminement choisi pour récupérer le CSR vous devrez envoyer votre demande de signature de CSR à la DTI de l'Université Laval (aide@dti.ulaval.ca). Vous pouvez vous aider de l'exemple suivant comme texte accompagnant votre demande, quoiqu'il en soit bien mentionner explicitement qu'il s'agit d'un certificat à destination d'une machine sous //ulaval.ca// :
<file text>
Sujet: Signature de CSR pour sequences.ulaval.ca
Bonjour,

Pourriez-vous svp signer le CSR joint à ce message? 
</file>

  * Une fois votre demande traitée par la DTI, un message contenant une série de liens vous permettant de télécharger le certificat X.509 (valide généralement 3 ans, la durée est précisée dans le message au niveau de la ligne //Term//) en divers formats vous parviendra : 

<file text>
Hello,
You have successfully enrolled for a SSL certificate.
You now need to complete the following steps:

    Click the following link to download your SSL certificate
    Format(s) most suitable for your server software:
    as X509, Base64 encoded: https://hard.cert-manager.com/customer/ulaval/ssl?action=...

Other available formats:
as PKCS#7 Base64 encoded: https://hard.cert-manager.com/customer/ulaval/ssl?action=....
as PKCS#7 Bin encoded: https://hard.cert-manager.com/customer/ulaval/ssl?action=...
as X509 Certificate only, Base64 encoded: https://hard.cert-manager.com/customer/ulaval/ssl?action=...
as X509 Intermediates/root only, Base64 encoded: https://hard.cert-manager.com/customer/ulaval/ssl?action=...
as X509 Intermediates/root only Reverse, Base64 encoded: https://hard.cert-manager.com/customer/ulaval/ssl?action=...

(...)

Certificate Details:
Common Name : sequences.ulaval.ca
Subject Alternative Names :
Number of licenses :
SSL Type : EliteSSL Certificate
Term : 3 Year(s)
Server : OTHER

(...)
</file>

==== Mise en place du nouveau certificat dans le wallet ====

  * Cliquez sur le premier lien du message reçu confirmant la signature de votre CSR. Ce qui sera téléchargé sera en fait un ensemble de certificats en format PEM (encodé en base64) et non d'un certificat certificat X.509 unique. Chaque certificat de cet ensemble est délimité par ''%%-----BEGIN CERTIFICATE-----%%'' et ''%%-----END CERTIFICATE-----%%'' et ils sont dans l'ordre: 
    * (R) Le certificat racine de [[https://www.comodo.com/|Comodo]] (//Subject: C=SE, O=AddTrust AB, OU=AddTrust External TTP Network, CN=AddTrust External CA Root//)((Il est normal qu'Issuer et Subject soient identiques vu qu'il s'agit d'un certificat racine...))
    * (CA1) Une CA intermédaire de premier niveau chez Comodo (//Subject: C=GB, ST=Greater Manchester, L=Salford, O=COMODO CA Limited, CN=COMODO RSA Certification Authority//)
    * (CA2) Une CA intermédaire de second niveau chez Comodo (//C=GB, ST=Greater Manchester, L=Salford, O=COMODO CA Limited, CN=COMODO RSA Organization Validation Secure Server CA//)
    * (EE) Du certificat de l'entité finale qui correspond au serveur Web de la machine sequence dont le FQDN (CN) est sequences.ulaval.ca (//Subject: C=CA/postalCode=G1V 0A6, ST=Quebec, L=Quebec/street=Local 2410/street=1055, av du Seminaire, O=Universite Laval, OU=Service de Sequencage, OU=Hosted by Universite Laval, OU=EliteSSL, **CN=sequences.ulaval.ca**//)

<file text sequences_ulaval_ca.cer>
-----BEGIN CERTIFICATE-----  <== Certificat (R)
-----END CERTIFICATE-----
</file>

<note tip>Vous pouvez contrôler « en clair » le contenu de cet ensemble à l'aide du script ''/root/show-certificates.pl'' qui est présent sur la machine sequences. Pour ce faire, copiez l'ensemble de certificats que vous venez de télécharger sur la machine sequences dans le répertoire ''/tmp''' et faites : ''/root/show-certificates.pl /tmp/sequences_ulaval_ca.cer''.</note>

  * Dans OWM, sélectionnez « Certificate: [Rquested] », faites clic-droit puis dans le menu contextuel choisissez l'option « Import user certificate... » (alternative: menu //Operations// => //Import user certificate...//)
{{:exploitationtechno:renouv_cert_sequences_e9.png?300|}}

  * OWM vous prospose ensuite la possibilité de procéder à l'import du certificat par simple copier/coller (ce qui est fait ici) ou par import d'un fichier texte. 
{{:exploitationtechno:renouv_cert_sequences_e10.png?300|}}

  * A présent il vous reste à coller tout simplement à copier (<key>C-%%C%%</key>) tout ce qui est entre le dernier ''%%-----BEGIN CERTIFICATE-----%%'' et ''%%-----END CERTIFICATE-----%%'' (en les incluant !) et le coller (<key>C-V</key>) dans la fenêtre d'OWM et cliquer sur ''Ok'' pour procéder à l'import :
{{:exploitationtechno:renouv_cert_sequences_e11.png?300|}}

  * Au bout de quelques secondes, le certificat devrait être importé. Il ne vous reste plus qu'à redémarrer l'instance d'OHS !
{{:exploitationtechno:renouv_cert_sequences_e12.png?300|}}

<note important>Il est possible possible qu'OWN rejette votre certificat si les autres certificats de la chaine de confiance (identifiés comme CA1/CA2 et R ci-avant) sont absents du //wallet// ou ne sont plus à jour. Dans ce cas il va vous falloir les importer.</note> 

==== Mise en place des certificats des CA intermédiaires/racine dans le wallet ====

Dans le cas où OWM affiche « User certificate import has failed because the CA certificate does not exits », la démarche de résolution est similaire:

  * Confirmez que vous voulez importer le certificat par copier/coller de texte et faites exactement la même chose qu'expliqué précédemment mais cette fois avec l'avant-dernier certificat (CA2) contenu dans le fichier ''sequences_ulaval_ca.cer'' (n'oubliez pas d'inclure le ''%%-----BEGIN CERTIFICATE-----%%'' et le ''%%-----END CERTIFICATE-----%%'' !).

  * Il est possible que l'import de la CA de second niveau échoue avec la même erreur dans ce cas, tentez d'importer le certificat de la CA de premier niveau (CA1) qui est en deuxième position dans dans le fichier ''sequences_ulaval_ca.cer''. Si ce dernier import échoue, importez le certificat racine (R) qui est en première position dans le fichier ''sequences_ulaval_ca.cer''.

  * C'est reparti pour un tour ! Si vous venez d'importer le certificat racine vous devrez importer le certificat de la CA de premier niveau (CA1) puis celui de la CA second niveau (CA2) puis le certificat de la machine elle-même (EE). **L'import doit toujours se faire « de haut en bas en haut » pour qu'OWM puisse valider le certificat que vous importez.**

===== Renouvellement du certificat avec orapki =====

A FINIR !
==== Creation du nouveau wallet ====

  * Ouvrir une session comme utilisateur //root// et prendre l'identité de l'utilisateur //oracle//
  * Créer un nouveau wallet((Techniquement parlant le wallet est en fait un fichier PKCS#12, il contient donc une clé privée dont la longueur est ici de 2048 bits))
  ''# orapki wallet create -wallet mywallet -pwd <voir le mot de passe dans le keepass bioinfo> -auto_login''
  * Ajouter dans le wallet les certificats de l'ensemble de la chaine de confiance qui va signer nos CSR, en débutant par la CA racine puis la ou la ou CA intermédaires dans l'ordre((https://onemoretech.wordpress.com/2011/09/08/orapki-cheatsheet/)). 
  * 
  * Ajouter dans le wallet une requête de certificat (Certificate Request ou //CSR//), il est très important que ce qui est mis au niveau de l'attribut CN soit exactement ce qui est mis ici((Correspond exactement au FQDN de la machine sequences soit sequences.ulaval.ca, ne pas mettre autre chose!))
  ''# orapki wallet add -wallet mywallet -dn "C=CA, ST=Qc, L=Quebec, O=Centre de recherche du CHU, OU=Service de Sequencage, CN=sequences.ulaval.ca/emailAddress=support@genome.ulaval.ca" -keysize 2048 -pwd <voir le mot de passe dans le keepass bioinfo>''
  * Extraire ensuite le CSR du wallet :

===== Redémarrage de l'instance d'OHS =====

Une fois le certificat importé dans le //wallet// de l'instance OHS, il va vous falloir la redémarrer pour prendre en compte les modifications apportées. Pour ce faire:

  * Examiner le status des  composantes Oracle iAS (il n'y a qu'une instance sur sequences qui s'appelle **ohs1**) :
<konsole>**$ opmnctl status**
%%Processes in Instance: murin
---------------------------------+--------------------+---------+---------
ias-component                    | process-type       |     pid | status  
---------------------------------+--------------------+---------+---------
ohs1                             | OHS                |   22154 | Alive%%
</konsole>

  * Redémarrez l'instance **ohs1**, il ne devrait pas y avoir d'erreur... :

<konsole>**$ opmnctl restartproc ias-component=ohs1**
</konsole>

  * Vérifiez avec un navigateur web que l'ouverture de l'URL https://sequences.ulaval.ca se fait sans aucun message indiquant un certificat serveur expiré. 
