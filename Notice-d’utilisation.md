
Notice d’utilisation
=====================


Plugin printercounters
-----------------------
 

Table des matières
-----------------------
[1.       	 Prérequis](#_Toc391651108)

[1.1         Versions](#_Toc391651109)

[1.2         SNMP](#_Toc391651110)

[1.3         CRON](#_Toc391651111)

[2.       Menu](#_Toc391651112)

[2.1         Le suivi des compteurs](#_Toc391651113)

[2.2         Le suivi du budget](#_Toc391651114)

[3.       Configuration du moteur d’interrogation](#_Toc391651115)

[3.1         Authentification SNMP](#_Toc391651116)

[3.2         Types de compteurs](#_Toc391651117)

[3.3         Modèles de relevé](#_Toc391651118)

[3.3.1         Formulaire principal](#_Toc391651119)

[3.3.2         Ajout des types de compteurs](#_Toc391651120)

[3.3.3         Liaison des imprimantes](#_Toc391651121)

[3.3.4         Ajout des sysdescr](#_Toc391651122)

[3.3.5         Tests de conformité](#_Toc391651123)

[3.3.5.1         Conformité MAC](#_Toc391651124)

[3.3.5.2         Conformité du numéro de série](#_Toc391651125)

[3.3.5.3         Conformité du sysdesc](#_Toc391651126)

[3.4         Configuration des imprimantes](#_Toc391651127)

[3.4.1         Actions massives](#_Toc391651128)

[3.4.2         Onglet relevés](#_Toc391651129)

[4.       Configuration du suivi des budgets](#_Toc391651130)

[4.1         Modèles de facturation](#_Toc391651131)

[4.1.1         Formulaire principal](#_Toc391651132)

[4.1.2         Ajout des types de compteur](#_Toc391651133)

[4.1.3         Liaison des imprimantes](#_Toc391651134)

[4.2         Budget](#_Toc391651135)

[4.2.1         Répartition sur les entités parents](#_Toc391651136)

[4.2.2         Formulaire](#_Toc391651137)

[4.2.3         Liste des budgets](#_Toc391651138)

[5.       Interrogation des imprimantes](#_Toc391651139)

[5.1         Historique des relevés](#_Toc391651140)

[5.1.1         Edition des relevés](#_Toc391651141)

[5.2         Désactivation des relevés automatiques](#_Toc391651142)

[5.2         Planification des relevés](#_Toc391651143)

[6.       Actions supplémentaires](#_Toc391651144)

[6.1         Relevé immédiat](#_Toc391651145)

[6.2         Ajouter un relevé manuel](#_Toc391651146)

[6.3         Ajouter un relevé manuel sans restrictions](#_Toc391651147)

[6.4         Mettre à jour le TCO global](#_Toc391651148)

[6.5         Mettre à jour la position de compteur](#_Toc391651149)

[7.       Transfert d’entité](#_Toc391651150)

[7.1         Modèle de relevé](#_Toc391651151)

[7.2         Modèle de facturation](#_Toc391651152)

[8.       Création des tickets](#_Toc391651153)

[8.1         Formulaire de configuration](#_Toc391651154)

[8.2         Liste des tickets crées](#_Toc391651155)

[8.3         Exemple de ticket créé](#_Toc391651156)

[9.       Rapports](#_Toc391651157)

[9.1         Coûts d’usage mensuel des imprimantes / enveloppe budgétaire](#_Toc391651158)

[9.2         Evolution des volumes couleur/monochrome](#_Toc391651159)



1.     Prérequis <a id="_Toc391651108"></a> 
=================
1.1      Versions <a id="_Toc391651109"></a> 
-------------------
Pour fonctionner le plugin printercounters doit être installé sur une
version de GLPI \>= 0.84 et une version de PHP \>= 5.4.

L’extension SNMP de PHP doit être chargée.

1.2      SNMP <a id="_Toc391651110"></a> 
-------------------
Afin d'utiliser les fonctions SNMP, le paquet « NET-SNMP »doit être
installé. Les fonctions SNMPv3 ne sont disponibles que lorsque le paquet
« OpenSSL » est installé.

Depuis PHP 5.4.0, Net-SNMP version 5.3+ est nécessaire pour les
installations sous Unix, et Net-SNMP version 5.4+ sous Windows.

1.3      CRON <a id="_Toc391651111"></a> 
-------------------
Pour que l’interrogation automatique fonctionne un CRON devra être
configuré sur le serveur au préalable.


2.     Menu <a id="_Toc391651112"></a>
============
Le menu principal du plugin regroupe toutes les fonctionnalités
disponibles pour le suivi des compteurs et le suivi du budget.

![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image003.jpg)

2.1      Le suivi des compteurs <a id="_Toc391651113"></a>
--------------------------------------
La section des suivis de compteurs regroupe :

La gestion des modèles de relevés

-   Ajouter des types de compteurs avec leurs OID
-   Lier des imprimantes aux modèles de relevés
-   Ajouter une liste de « sysdescr »

La gestion des types de compteurs

-   Ajout des intitulés des types de compteurs

La visualisation des relevés planifiés, terminés ou en cours

La gestion de l’authentification SNMP

La gestion du plugin

-   Configuration de la création de tickets pour les erreurs de relevé
-   Configuration du moteur d’interrogation
-   Visualisation des processus en cours lors d’une interrogation
    automatique


2.2      Le suivi du budget <a id="_Toc391651114"></a>
--------------------------------------
La section des suivis du budget regroupe :

- La gestion des modèles de facturation

	- Ajouter des types de compteurs avec leurs coûts

	- Lier des imprimantes aux modèles de facturation

- La gestion des enveloppes budgétaires

	- Création des enveloppes budgétaire

	- Visualisation des budgets par arborescence d’entité

3.     Configuration du moteur d’interrogation <a id="_Toc391651115"></a>
================================================
La configuration du moteur d’interrogation se fait par étapes.

3.1      Authentification SNMP <a id="_Toc391651116"></a>
--------------------------------------
Il est possible de créer plusieurs modèles d’interrogation SNMP, qui
sont utilisé pour initialiser la session SNMP avec l’imprimante.

La première étape consiste à créer un modèle d’authentification SNMP
pour pouvoir interroger les imprimantes

Pour cela cliquer sur « Authentification SNMP » dans le menu du plugin,
puis sur le symbole « + ».

![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image004.jpg)

**Note :** la version SNMP V3 ne fonctionne qu’avec une version de
NET-SNMP installée avec OpenSSL.

Les champs « Cryptage d’authentification », « Cryptage de données »,
« utilisateur », « Mot de passe d’authentification », « Mot de passe des
données » ne servent que pour la version 3 de SNMP.

3.2      Types de compteurs <a id="_Toc391651117"></a>
--------------------------------------
Les types des compteurs sont les noms donnés aux compteurs de
l’imprimante.

La seconde étape consiste à créer les types de compteurs qui pourront
être ajoutés dans le modèle de relevé et le modèle de facturation. Pour
cela cliquer sur « Types de compteur » dans le menu du plugin, puis sur
le symbole « + ».

![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image005.jpg)


3.3      Modèles de relevé <a id="_Toc391651118"></a>
--------------------------------------
Un modèle de relevé se compose de plusieurs types de compteurs et est
lié à une imprimante. Lors de l’interrogation SNMP les types de compteur
du modèle de relevé de l’imprimante sont utilisés.

La troisième étape consiste à créer les modèles de relevé de compteurs.
Pour cela cliquer sur « Modèles de relevé» dans le menu du plugin, puis
sur le symbole « + ».

Le modèle de relevé est divisé en 3 onglets :

- Type de compteur du modèle de relevé

- Objets liés

- Sysdescr

3.3.1     Formulaire principal <a id="_Toc391651119"></a>
--------------------------------------
![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image006.jpg)

Le formulaire principal permet d’activer ou non les tests de conformité
matériels (MAC, sysdescr, numéro de série).

3.3.2     Ajout des types de compteurs <a id="_Toc391651120"></a>
--------------------------------------
![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image007.jpg)

L’onglet « Type de compteur du modèle de relevé » permet d’ajouter les
types de compteurs avec les OID correspondantes.

Chaque type de compteur doit correspondre à un OID. C’est l’OID qui
permet de retrouver les valeurs de compteur sur l’imprimante.

Le champ « Type d’OID » permet de savoir le type de l’OID renseigné :

- Couleur

- Monochrome

- Noir et blanc

- Bichromie

- Numéro de série : ce type est utilisé pour les tests de conformité de numéro de série

- Sysdescr : ce type est utilisé pour les tests de conformité sysdescr

- Autre

Les types de compteurs ne peuvent être modifiés si le modèle de relevé
est lié à un modèle de facturation.

3.3.3     Liaison des imprimantes <a id="_Toc391651121"></a>
--------------------------------------
![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image008.jpg)

Le deuxième onglet permet de lier le modèle de relevé aux imprimantes.

3.3.4     Ajout des sysdescr <a id="_Toc391651122"></a>
--------------------------------------
![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image009.jpg)

Le troisième onglet permet  d’ajouter une liste de sysdescr qui servira
aux tests de conformité sysdescr de l’imprimante.


3.3.5     Tests de conformité <a id="_Toc391651123"></a>
--------------------------------------
Les tests permettent de vérifier si les informations enregistrées dans
GLPI correspondent aux informations disponibles sur l’imprimante.

Si l’un de ces tests échoue, les compteurs sont fixés à 0 et le type de
relevé est enregistré en « erreur hôte » avec un résultat « échec + nom
de l’erreur ».

Les tests de conformités s’exécutent en fonction de la configuration du
modèle de relevé. 3 tests de conformités sont disponibles :

3.3.5.1  Conformité MAC <a id="_Toc391651124"></a>
-------------------------
Comparaison entre les adresse MAC de chaque carte de l’imprimante dans
GLPI et le résultat de l’OID « .1.3.6.1.2.1.2.2.1.6 ».

3.3.5.2  Conformité du numéro de série <a id="_Toc391651125"></a>
--------------------------------------
Comparaison entre le numéro de série de l’imprimante et le résultat de
l’OID de type « Numéro de série » spécifié dans le modèle de relevé.

**Note :** Si ce test de conformité est configuré à « Oui » dans le modèle, il faut impérativement renseigner l’OID du numéro de série, sinon le test n’a pas lieu.

3.3.5.3  Conformité du sysdesc <a id="_Toc391651126"></a>
--------------------------------------
Comparaison entre la liste de sysdescr du modèle de relevé et le résultat de l’OID de type « sysdescr » spécifié dans le modèle de relevé.

**Note :** Si ce test de conformité est configuré à « Oui » dans le modèle, il faut impérativement renseigner l’OID du sysdescr, sinon le test n’a pas lieu.
Il faut aussi renseigner une liste des sysdescr dans l’onglet « sysdescr » du modèle de relevé, pour pouvoir effectuer les comparaisons avec la valeur de l’imprimante interrogée.



3.4      Configuration des imprimantes <a id="_Toc391651127"></a>
--------------------------------------
La troisième étape consiste à configurer les imprimantes pour
l’interrogation SNMP. Cette configuration se compose des champs
suivants :

- Modèle de relevé

- Authentification SNMP

- Activation des relevés automatiques

- Périodicité des relevés automatiques

- Nombre de réessaies

- Délai maximum (entre chaque essai)

Si le modèle de relevé et l’authentification SNMP ne sont pas renseignés
il sera impossible d’interroger l’imprimante.

3.4.1     Actions massives <a id="_Toc391651128"></a>
--------------------------------------
![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image010.jpg)

Cette configuration peut se faire en « actions massives ». Il est par
exemple possible d’affecter massivement un modèle de relevé pour
plusieurs imprimantes.

3.4.2     Onglet relevés <a id="_Toc391651129"></a>
--------------------------------------
![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image011.jpg)

Cette configuration peut aussi se faire via l’onglet « Relevés » de
chaque imprimante.

4.     Configuration du suivi des budgets <a id="_Toc391651130"></a>
==========================================
La configuration du suivi des budgets se fait par étapes.

4.1      Modèles de facturation <a id="_Toc391651131"></a>
--------------------------------------
Un modèle de facturation se compose de plusieurs types de compteurs et
est lié à une imprimante. Il permet de définir les coûts de chaque type
de compteurs. Il peut exister plusieurs modèles de facturation pour une
imprimante.

Le coût de chaque relevé est calculé avec un modèle de facturation selon
la correspondance de sa date d’application.

La première étape consiste à créer les modèles de facturation pour
pouvoir calculer les coûts des relevés. Pour cela cliquer sur « Modèles
de facturation» dans le menu du plugin, puis sur le symbole « + ».

Le modèle de facturation est divisé en 2 onglets :

- Type de compteur du modèle de relevé

- Objets liés

4.1.1     Formulaire principal <a id="_Toc391651132"></a>
--------------------------------------
![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image012.jpg)

Le formulaire du modèle de facturation se compose du modèle de relevé,
d’une date d’application, du budget, du contrat et du fournisseur.

Il ne peut y avoir deux dates d’application identiques liées à un même
modèle de relevé.

4.1.2     Ajout des types de compteur <a id="_Toc391651133"></a>
--------------------------------------
![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image013.jpg)

Le premier onglet permet d’ajouter les types de compteurs avec les coûts
correspondants.

Après sélection du modèle de relevé les types de compteurs sont
automatiquement ajoutés au modèle de facturation. Si le modèle de relevé
est changé, les types de compteurs et les données de coûts seront
écrasés.

4.1.3     Liaison des imprimantes <a id="_Toc391651134"></a>
--------------------------------------
![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image014.jpg)

Le deuxième onglet permet de lier le modèle de facturation aux
imprimantes.

Il est aussi possible de lier des modèles de facturation via l’onglet
« Modèle de facturation » de l’imprimante.

![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image015.jpg)

La liaison avec une imprimante dépend du modèle de relevé. Si le modèle
de relevé de l’imprimante ne correspond pas à celui du modèle de
facturation, il est impossible de l’ajouter.

 

4.2      Budget <a id="_Toc391651135"></a>
-------------------
La deuxième étape consiste à créer les budgets pour pouvoir répartir les
coûts de relevés sur chaque entité. Pour cela cliquer sur « Budget» dans
le menu du plugin, puis sur le symbole « + ».

Les budgets regroupent les coûts de tous les relevés des imprimantes,
par entité.

Les coûts des relevés sont imputés en fonction des dates des budgets.

4.2.1     Répartition sur les entités parents <a id="_Toc391651136"></a>
---------------------------------------------------------
Les coûts des entités filles sont répercutés sur les budgets des entités
parentes si la période coïncide.

Il y a 3 cas de figure :

-   Le budget parent est dans la période du budget enfant :

![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image016.jpg)

-   Le budget enfant est dans la période du budget parent :

![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image017.jpg)

-   Intersection entre les périodes des budgets parent et enfant :

![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image018.jpg)

4.2.2     Formulaire <a id="_Toc391651137"></a>
--------------------------------------
![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image019.jpg)

Le formulaire du budget se compose du montant, et des dates de début et de fin. Pour ajouter un budget sur une entité, il faut d’abord se placer sur l’entité voulue.

Le montant d’un budget ne peut pas excéder celui du budget de l’entité
parente.

4.2.3     Liste des budgets <a id="_Toc391651138"></a>
--------------------------------------
![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image020.jpg)

Cette liste est visible en cliquant sur « Budget » dans le menu du
plugin.

La liste des budgets s’affiche en fonction de l’arborescence des
entités.

Un bloc de recherche permet de filtrer les résultats. Il est possible
d’exporter les données au format PDF, CSV, SLK.

5.     Interrogation des imprimantes <a id="_Toc391651139"></a>
=======================================
Une fois le plugin et les imprimantes configurées, l’interrogation
automatique peut se dérouler convenablement.

5.1      Historique des relevés <a id="_Toc391651140"></a>
--------------------------------------
Les différents relevés de compteurs sont visibles dans l’onglet
« Relevés » de chaque imprimante.

![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image021.jpg)

L’historique des relevés permet d’afficher les volumes, les coûts et le
budget imputé pour chaque relevé de compteur.

Un bloc de recherche permet de filtrer les résultats. Il est possible
d’exporter les données au format PDF, CSV, SLK.

5.1.1     Edition des relevés <a id="_Toc391651141"></a>
--------------------------------------
Il est possible d’éditer les relevés si le profil de l’utilisateur y est
autorisé. Les relevés sont alors éditables en cliquant sur la ligne
voulue.

Pour autoriser l’édition sur un profil, aller dans « Administration \>
Profil \> Printercounters » et sélectionner l’option « Droit de mise à
jour des relevés » à « Oui ».


5.2      Désactivation des relevés automatiques <a id="_Toc391651142"></a>
---------------------------------------------------------
Il existe 2 façons de bloquer les relevés automatiques :

Sur chaque imprimante dans l’onglet « Relevés » ou en action massive
avec la fonction « Activer les relevés automatiques ».

Dans la configuration du plugin disponible en cliquant sur « Gestion du
plugin » dans le menu :

-   Blocage général des relevés automatiques
-   Arrêt des processus en cours

5.3		Planification des relevés <a id="_Toc391651143"></a>
---------------------------------------------------------
Pour visualiser la planification des relevés d’imprimantes, cliquer sur « Planification» dans le menu du plugin. La liste suivante apparait : 
 
![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image022.jpg)

Il est possible de filtrer les résultats par : 
•	Etat (planifié, en cours, terminé)
•	Résultat (succès, échec)
•	Périodicité
•	Date 
•	Entité 

6.     Actions supplémentaires <a id="_Toc391651144"></a>
================================
Sur chaque imprimante des actions supplémentaires sont disponibles dans
l’onglet « Relevés ».

![](https://raw.githubusercontent.com/wiki/InfotelGLPI/printercounters/notice/image024.jpg)

Ces actions sont aussi disponibles en « actions massives » dans la liste
des imprimantes.

6.1      Relevé immédiat <a id="_Toc391651145"></a>
--------------------------------------
Le relevé immédiat permet d’interroger l’imprimante et d’enregistrer son
relevé directement.

6.2      Ajouter un relevé manuel <a id="_Toc391651146"></a>
--------------------------------------
En cliquant sur « Ajouter un relevé manuel », des champs d’édition des
compteurs apparaissent dans une fenêtre modale. En cliquant sur «
Ajouter » l’historique se met à jour avec le nouveau relevé.

Le relevé ne s’ajoute pas et affiche un message d’erreur, si un compteur
est inférieur à celui du relevé précédent.

6.3		Ajouter un relevé manuel sans restrictions <a id="_Toc391651147"></a>
--------------------------------------
Cette action est identique à « Ajouter un relevé manuel », sauf qu’aucun contrôle n’est fait sur les valeurs ajoutées. Il est donc possible d’ajouter des valeurs de compteurs inférieures aux précédentes.
Note : Cette action est uniquement visible en activant un droit spécifique sur le profil de l’utilisateur.


6.4      Mettre à jour le TCO global <a id="_Toc391651148"></a>
--------------------------------------
En cliquant sur « Mettre à jour le TCO global », le champ « TCO global »
intégrant la somme des relevés, sera injecté dans le formulaire existant
de l’onglet « Gestion » des imprimantes. Il sera visible en dessous du
champ TCO déjà existant.

La colonne « TCO global » intégrant la somme des relevés devra être
visible au niveau de la liste des imprimantes.

6.5      Mettre à jour la position de compteur <a id="_Toc391651149"></a>
---------------------------------------------------------
L’action « Mettre à jour la position de compteur » permet de mettre à
jour l’attribut « position compteur » du périphérique (existant sous
GLPI) sur la base de l’OID prtMarkerLifeCount.1.1
(1.3.6.1.2.1.43.10.2.1.4.1.1) du RFC 1213.

7.     Transfert d’entité <a id="_Toc3916511450"></a>
===========================
Le transfert d’une imprimante sur une autre entité a un impact sur le
modèle de relevé et le modèle de facturation

7.1      Modèle de relevé <a id="_Toc391651151"></a>
--------------------------------------
Le modèle de relevé lié à l’imprimante est dupliqué sur la nouvelle
entité de l’imprimante.

**Note :** Si le modèle de relevé est défini sur une entité parente en
mode récursif, il ne sera pas dupliqué sur l’entité fille.

7.2      Modèle de facturation <a id="_Toc391651152"></a>
--------------------------------------
Le modèle de facturation lié à l’imprimante est dupliqué sur la nouvelle
entité de l’imprimante.

**Note :** Si le modèle de facturation est défini sur une entité parente
en mode récursif, il ne sera pas dupliqué sur l’entité fille.

8.	Création des tickets <a id="_Toc391651153"></a>
--------------------------------------
Des tickets sont créés dans les cas suivants : 

- Un nombre paramétrable d’erreurs consécutives (« erreur relevé » et/ou « erreur hôte »). 

- Absence de relevé de type « automatique » ou « manuel » depuis un délai paramétrable en nombre de jours, et en fonction du statut du périphérique, la règle du OU s’appliquant pour lister les statuts éligibles.

8.1	Formulaire de configuration <a id="_Toc391651154"></a>
--------------------------------------
La partie création de ticket est disponible dans le menu du plugin, en cliquant sur le bouton « Gestion du plugin » et l’onglet « Création de tickets ».
 
Ce formulaire se divise en 3 parties : 

- configurer la création de tickets pour les erreurs consécutives depuis un temps défini.

- configurer la création de tickets pour les relevés en échec depuis un temps défini et en fonction du statut de l’élément.

- configurer les champs des tickets créés : Catégorie du ticket, attribution au ticket du groupe technique et au responsable technique de l’imprimante, description du ticket
 
8.2	Liste des tickets crées <a id="_Toc391651155"></a>
--------------------------------------
Une tâche automatique se charge de trouver les imprimantes concernées et de créer les tickets liés.
La liste de ces tickets est disponible sous le formulaire de configuration. Les tickets sont aussi visibles dans la partie « Tickets » de GLPI.

8.3	Exemple de ticket créé <a id="_Toc391651156"></a>
--------------------------------------
Les tickets sont créés avec les champs configurés au préalable. 
Le demandeur du ticket est l’utilisateur de l’imprimante, le groupe attribué est le groupe technique de l’imprimante, l’utilisateur attribué est le responsable technique de l’imprimante.
 
9.	Rapports <a id="_Toc391651157"></a>
--------------------------------------
Des rapports sont disponibles avec le plugin « Plus de rapports » concernant : 

- La visualisation graphique des coûts d’usage mensuel cumulés par rapport à une courbe linéaire cumulée représentant l’enveloppe repartie mensuellement. La visualisation pourra être globale (entité) ou ciblée (sous-entité).

- La visualisation de l’évolution des volumes couleurs / monochrome en courbes superposées. La visualisation pourra être globale (entité) ou ciblée (sous-entité). 
 
9.1	Coûts d’usage mensuel des imprimantes / enveloppe budgétaire <a id="_Toc391651158"></a>
--------------------------------------
Ce graphique montre la répartition du budget et des coûts de relevés par mois.
 
9.2	Evolution des volumes couleur/monochrome <a id="_Toc391651159"></a>
--------------------------------------
Ce graphique montre la répartition des volumes des pages couleur et monochrome par mois.

