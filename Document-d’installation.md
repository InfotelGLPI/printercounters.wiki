Document d’installation
========================

Plugin printercounters
 -----------------------

 
Table des matières
--------------------
[1.       Installation](#_Toc389657207)

[1.1         Versions](#_Toc389657208)

[1.2         SNMP](#_Toc389657209)

[1.3         CRON](#_Toc389657210)

[1.4         Installation du plugin](#_Toc389657211)

[1.5         Désinstallation du plugin](#_Toc389657212)

 
1.     Installation <a id="_Toc389657207"></a> 
====================
1.1      Versions <a id="_Toc389657208"></a> 
------------------
Pour fonctionner le plugin printercounters doit être installé sur une
version de GLPI \>= 0.84 et une version de PHP \>= 5.4.

L’extension SNMP de PHP doit être chargée.

1.2      SNMP <a id="_Toc389657209"></a> 
------------------
Afin d'utiliser les fonctions SNMP, le paquet « NET-SNMP »doit être
installé. Les fonctions SNMPv3 ne sont disponibles que lorsque le paquet
« OpenSSL » est installé.

Depuis PHP 5.4.0, Net-SNMP version 5.3+ est nécessaire pour les
installations sous Unix, et Net-SNMP version 5.4+ sous Windows.

1.3      CRON <a id="_Toc389657210"></a> 
------------------
Pour que l’interrogation automatique fonctionne un CRON doit être
configuré sur le serveur avec une commande ressemblant à celle-ci :

<codeph>*php /var/www/html/glpi/plugins/printercounters/scripts/run.php –sonprocess\_nbr=4 –itemtype=Printer*</codeph>

Cette commande prend 2 arguments :

- sonprocess\_nbr : Nombre de processus se répartissant
    l’interrogation des imprimantes
- itemtype : Type d’objet

Le CRON peut être configuré pour s’exécuter toutes les heures, par
exemple :

<codeph>
*00 09-18 \* \* \* php
/var/www/html/glpi/plugins/printercounters/scripts/run.php
–sonprocess\_nbr=4 –itemtype=Printer*
</codeph>

Ce CRON s’exécute toute les heures entre 9H et 18H.

**Note** : Le CRON doit être exécuté par l’utilisateur « apache ».

1.4      Installation du plugin <a id="_Toc389657211"></a> 
------------------------------------
Le plugin est contenu dans un dossier intitulé « printercounters ».
L’installation sur GLPI se fait en copiant ce dossier dans le répertoire
« plugins » de GLPI.

Il faut ensuite se connecter sur l’interface de GLPI et aller dans
l’interface des plugins « configuration \> Plugins ».

![](https://github.com/InfotelGLPI/printercounters/wiki/document d'installation - printercounters_fichiers\image003.jpg)

Ensuite appuyer sur le bouton « Installer » près du nom du plugin, puis
« activer ».

Le plugin est alors en état de fonctionner sur GLPI et est disponible
dans le menu « Plugins ».

1.5      Désinstallation du plugin <a id="_Toc389657212"></a>
------------------------------------
Dans l’interface des plugins « Configuration \> Plugins », appuyer sur
le bouton « Désinstaller ».

![](https://github.com/InfotelGLPI/printercounters/wiki/document d'installation - printercounters_fichiers\image004.jpg)

Cela a pour effet de supprimer toutes les données du plugin et de le
désactiver.
