---
title: "Introduction au DNS"
description: "Présentation des principaux concepts du système des noms de domaine DNS."
show_toc: true
---

## Introduction

Cette ressource est une synthèse des différents concepts et mécanismes du DNS.  
Elle permet de se familiariser avec son fonctionnement global avant d'aller explorer ses différents points plus en profondeur.

---

## 🤓 Objectifs

- ✅ Découvrir ou se remémorer les principaux concepts du DNS
- ✅ Assurer une bonne compréhension générale du sujet

## Le système des noms de domaine

Un·e utilisateur·ice souhaitant accéder à des services rendus disponibles via un réseau a besoin d'identifiants pour pouvoir les désigner, les nommer.

> **Exemple :**  
> Je souhaite me connecter pour ouvrir un interpréteur de commande (un *shell*) sur un ordinateur distant via SSH (Secure Shell) j'ai besoin a minima de pouvoir indiquer à mon client SSH la machine distante sur laquelle je souhaite me connecter.

Ces identifiants sont souvent définis en rapport avec des considérations techniques ce qui peut les rendre peu pratique à manipuler par des humains.

Le système des noms de domaine (ou DNS pour *Domain Name System*) permet, entre autre, d'associer à des identifiants conçus pour des êtres humains, des informations techniques (identifiants ou autres) nécessaires aux applications. Il peut ainsi être qualifié de service d'infrastructure indispensable à **Internet**.

Quand on se penche sur la question de sa nature, il s'avère que définir et bien comprendre **DNS** n'est pas si facile qu'il n'y paraît.

Avant d'explorer en résumé comment il fonctionne puis de décrire des cas d'usage, regardons rapidement d'où il vient.

### 📚 Un peu d'histoire

Avant DNS, la question des noms d'hôtes (machines présentes sur l'Internet naissant), de leur association avec des adresses IP et de la diffusion de ces correspondances était résolue, essentiellement à la main, à l'aide d'un fichier `HOSTS.TXT` notamment géré par [Jon Postel](https://en.wikipedia.org/wiki/Jon_Postel) au sein du [NIC](https://en.wikipedia.org/wiki/InterNIC).

Lorsqu'un changement intervenait sur le réseau (nouvel hôte, disparition ou modification d'un hôte existant) l'information devait être communiquée à Jon Postel qui mettait le fichier à jour et le rendait disponible via FTP (File Transfer Protocol) pour que tout le monde puisse acceder à cette nouvelle information.

Note : une réminiscence de ce mécanisme subsiste aujourd'hui dans les fichiers [hosts](https://en.wikipedia.org/wiki/Hosts_(file)) présents dans les systèmes d'exploitation.
{:.alert-info}

Ce système ne pouvant évidemment pas passer à l'échelle d'un Internet planétaire, [Elizabeth Feinler](https://fr.wikipedia.org/wiki/Elizabeth_J._Feinler), la directrice du NIC, lance un projet pour résoudre ce problème. DNS venait de naître.

Ses bases rédigées par [Paul Mockapetris](https://en.wikipedia.org/wiki/Paul_Mockapetris) sont posées dans les RFC [882](https://datatracker.ietf.org/doc/html/rfc882) et [883](https://datatracker.ietf.org/doc/html/rfc883).

### ⚙️ Fonctionnement général

DNS introduit la notion de nom de domaine. Subtilement différente de la notion de nom d'hôte, elle consiste en une liste ordonnée de composants.  
Une autre façon de décrire les noms de domaine est de parler d'un système de nommage arborescent. Chaque composant étant sous (dans une représentation arborescente classique en informatique ou la racine se trouve en haut), ou à gauche (dans une écriture occidentale classique comme le Français ou l'Anglais ou l'on écrit de gauche à droite) d'un autre composant à l'exception d'un seul appelé la racine.

On peut ainsi dire que la racine contient un ensemble de sous domaines et que chacun de ces sous domaines peut lui aussi en contenir, etc...

Les domaines sont classiquement noté en séparant les composants par un .

Ainsi **odyssey.wildcodeschool.com** est un nom de domaine constitué de 3 composants qui sont, en partant de la racine (donc de la droite) :

- **com** : qui est un sous domaine de la racine (ces domaines présent directement sous la racine sont appellés TLD pour *Top-Level Domain* ou Domaine de premier niveau.
- **wildcodeschool** : sous domaine de **com**
- **odyssey** : sous domaine de **wildcodeschool.com**

DNS est aussi une base de données répartie (au sens ou les informations qui la composent ne sont pas toutes enregistrées au même endroit) permettant d'associer des informations à des noms de domaine.  
Ces informations sont appelées des **Resource Records** (RR).  
Il existe plusieurs types de **RR** différents.  
Par exemple les enregistrements de type **A** contiennent des adresse IP version 4 ceux de type **AAAA**, des adresses IP version 6 et ceux de type **CNAME** contiennent le nom canonique associé au nom de domaine.

DNS est enfin un protocole de communication, sur un [modèle client/serveur](https://fr.wikipedia.org/wiki/Client-serveur).  
Il distingue d'ailleurs 2 types de serveurs :

- Les serveurs faisant autorité (*Authoritative server*) qui disposent des informations associées à un ou des domaines.
- Les serveurs récursifs ou résolveur (*Resolver*) qui interroge les serveurs faisant autorité pour récupérer l'information demandée par les clients DNS.

## Exemples de cas d'usage

Mais concrètement, à quoi ça sert ?  
Prenons deux exemples :

### 🌐 Consultation d'un site web

Supposons que je souhaite me connecter à odyssey.  
J'ouvre mon navigateur et je tape dans la barre d'adresse https://odyssey.wildcodeschool.com (ou je clique sur un lien, par exemple dans mes marques-pages, ce qui revient globalement au même).

Pour décider à quel hôte du réseau envoyer sa requête https, mon navigateur extrait le nom de domaine de l'adresse et obtient : `odyssey.wildcodeschool.com`.  
C'est à ce moment que commence la "partie DNS" qui est d'ailleurs transparente pour l'utilisateur.  
Le navigateur accède à une fonctionnalité du système pour demander les champs **AAAA** et **A** associés à ce nom de domaine.

Le système dispose dans sa configuration réseau, s'il est connecté à Internet et est bien configuré,  de l'adresse d'un ou plusieurs résolveurs DNS.  
Ces résolveurs peuvent être :

- Déployés sur le réseau interne par l'équipe d'administration systèmes et réseaux de l'entreprise
- Mis à disposition par le fournisseur d'accès dans le cadre d'un contrat d'accès à Internet
- Disponibles publiquement sur Internet

Il peut ainsi envoyer une requête conforme au protocole DNS à ce résolveur.

Le résolveur doit maintenant interroger la base de données répartie sur les serveurs faisant autorité. Il envoie donc une requête à l'un des serveurs de la racine pour lui demander la correspondance.  
Ce serveur racine n'a pas la réponse, il répond donc les adresses de l'ensemble des serveurs faisant autorité sur le sous domaine **com**.  
Le résolveur demande à l'un d'entre eux, qui, a priori, n'a pas la réponse non plus, et répond l'ensemble des adresses des serveurs faisant autorité sur le sous domaine **wildcodeschool.com**  
Le résolveur demande à l'un de ces serveurs, qui a probablement la réponse et qu'il renvoi donc au résolveur.

Le résolveur peut maintenant envoyer la réponse au client (et éventuellement la garder un temps en mémoire pour éviter de surcharger les serveurs faisant autorité).  
Le navigateur de la machine cliente peut donc maintenant faire sa requête **HTTPS**. La suite ne concerne plus DNS.

### 📰 Mise en ligne d'un site vitrine

Une coopérative de production de pommes souhaite publier un site pour développer sa présence et son identité en ligne.

Elle souhaite donc réserver un nom de domaine judicieusement choisi ce qui consiste dans un premier temps à choisir un nom et un domaine du DNS global dans lequel l'insérer.  
Le plus classique est de s'insérer dans un TLD.

Par exemple, elle le nom **pommedeterroir** comme sous domaine de **fr**.

Pour vérifier la disponibilité et réserver ce nom de domaine, il faut faire appel à un **bureau d'enregistrement** qui sert d'intermédiaire avec le **registre**.

Le **registre** est un organisme qui gère techniquement un ou des domaines. Par exemple, le domaine **fr** est géré par l'[AFNIC](https://www.afnic.fr).

Il existe une multitude de **bureaux d'enregistrement** qui offre souvent de nombreux autres services. La plupart des hébergeurs sont aussi **bureau d'enregistrement** par exemple.

Une fois le nom réservé, le registre doit insérer des informations dans ses serveurs faisant autorité pour la gestion de ce sous domaine.

Un serveur (ou plutôt plusieurs, pour assurer la robustesse du services) doivent être mis en place pour gérer (et donc faire autorité) sur ce nouveau domaine **pommedeterroir.fr**.  
Ces serveurs peuvent être déployés et administrés par la coopérative elle même, ou par un prestataire technique. La plupart des bureau d'enregistrement propose en général ce service.  
Les noms de l'ensemble de ces serveurs doivent être communiqués au registre pour qu'il puisse les insérer dans des enregistrements de type **NS** du nouveau domaine.

La délégation est maintenant effective et ce sont sur ces nouveaux serveurs faisant autorité sur le domaine **pommedeterroir.fr** qu'on va pouvoir insérer des enregistrements de type **A** et **AAAA** contenant les adresses IP du serveur web qui va héberger le site.  
Le déploiement de ce site n'est plus une question liée au DNS.

## Pour finir

Pour poursuivre après ce portrait très général du DNS, voici une conférence sur le sujet dans le cadre de [Il était une fois Internet](https://www.iletaitunefoisinternet.fr/) par [Stéphane Bortzmeyer](https://fr.wikipedia.org/wiki/St%C3%A9phane_Bortzmeyer), spécialiste du DNS travaillant à l'AFNIC.

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=QHVK666TFUI)

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=FPdefF34YK0)

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=KFHZL6bxsUo)

N'hésite pas aussi à parcourir la ressource suivante :

**RFC 9499 - DNS Terminology**

[BCP](https://fr.wikipedia.org/wiki/Best_Current_Practice) 219 qui précise un ensemble de termes associés au DNS et leur définition

[https://datatracker.ietf.org/doc/html/rfc9499](https://datatracker.ietf.org/doc/html/rfc9499)
{:.alert-info}

## ☝️ En résumé

DNS est un élément d'infrastructure indispensable à la plupart des services disponible via Internet.  
Il consiste en :

- Un système de nommage arborescent
- Une base de données répartie
- Un protocole de communication

Tout administratrice ou administrateur d'infrastructure digne de ce nom se doit de le connaître.
