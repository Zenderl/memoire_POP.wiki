# commentaire sur le modèle conceptuel (MCD)

ce document regroupe le commentaire de mon modèle conceptuel en se basant sur le modèle MCD importer sur github ainsi que mon [catalogue d'information](https://github.com/Zenderl/memoire_POP/wiki/catalogue-d'information). le MCD se divise entre les classe d'objet qui sont des _persistent item_ (en rose dans le modèle conceptuel) et les classes temporelle qui sont des _temporal entity_ (en vert dans le modèle conceptuel). les différentes classes sont reliées entre elles par des relations basées sur le mode 0..n > 1. dans la plupart des cas, les relations partent d'une classe temporelle vers une classe d'objet, cela permet de mieux concevoir le rôle de pivot qu'occupe ces classes temporelles. il y a néanmoins une exception avec les classes metier et groupe qui font une relation entre deux classes d'objets.

## personne
tout être humain. Dans l'exercice présent il s'agit des être humains composant la population d'étude. cela permet de notifier les informations de base sur les individus étudié.e.s afin de définir des critères de bases.
> ### propriétés
nom, prénom, sexe, pour certain.e.s la date de mort, sources. Il s'agit d'une classe objet (_persistent item_) par exemple "Marcelle Corswant est une femme morte en 2009"

## naissance
il s'agit d'indiquer la date de naissance d'un.e individu, cela permet de définir les époques étudiées. cette classe temporelle est en relation avec la classe personne et la classe lieu afin de pouvoir renseigner la date et le lieu de naissance
> ### propriétés 
date de naissance, sources. il sagit d'une classe temporelle (_temporal entity_). Par exemple XXXX

## lieu
cette classe permet de notifier les lieux auxquels sont lié.e.s les individus que ce soit par leur naissance ou les districts électoraux où ils.elles se présentent.
> ### propriétés
nom, district, sources. il s'agit d'une classe objet (_persistent item_), par exemple XXX

### relation
cette classe permet de notifier les relations entre les individus que ce soit les filiations, les mariages ou les fratries.
> ### propriétés
date, sources. il sagit d'une classe temporelle (_temporal entity_). Par exemple XXXX

## type
il s'agit de renseigner le type de relation qu'ont les individus afin d'obtenir une valeur comparable.
> ### propriétés
définition, sources. il s'agit d'une classe objet (_persistent item_). Par exemple XXX

## metier
Un métier ou tout autre type d'occupation. cela permet de faire une ébauche de CV des individus et voir leur parcours professionnel. cette classe d'objets est en relation avec la classe groupe qui permet de spécifier le métier en question et d'en permettre une meilleure classification.
> ### propriétés
nom, définition, sources. Il s'agit d'une classe objet (_persistent item_). par exemple XXX

## type
il s'agit de renseigner le type de métier que font les individus afin d'obtenir une valeur comparable. cela permet de définir les types de métiers représentés sur les listes au Grand Conseil.
> ### propriétés
définition, sources. il s'agit d'une classe objet (_persistent item_). Par exemple XXX

## membre
il s'agit d'une des classes les plus centrales dans le MCD, elle permet de renseigner sur les différents mandats dans des executifs et législatifs.
> ### propriétés
année début, année fin, sources. il s'agit d'une classe temporelle (_temporal entity_). par exemple XXX

## organisation
cette classe d'objet permet de répertorier les différentes organisations politiques (Grand Conseil et Conseil général) dont font partie les individus, ainsi que les districts de ces différentes organisations.
> ### propriétés
nom, définition, niveau politique, sources. il s'agit d'une classe objet (_persistent item_). par exemple XXX

## appartenance
il s'agit d'une des classes les plus centrales dans le MCD, elle permet de renseigner sur les différents appartenances des individus tant dans les partis politique ou les syndicats.
> ### propriétés
année début, année fin, sources. il s'agit d'une classe temporelle (_temporal entity_). par exemple XXX

## groupe
cette classe d'objet permet de répertorier les différentes groupes (partis politiques ou syndicats) dont font partie les individus.
> ### propriétés
nom, définition, sources. il s'agit d'une classe objet (_persistent item_). par exemple XXX

## type
cette classe d'objet permet de répertorier les différentes typologies des groupes dont font partie les individus.
> ### propriétés
définition, sources. il s'agit d'une classe objet (_persistent item_). par exemple XXX

## exercice
il s'agit d'une classe relationnelle, elle permet de renseigner sur les différents fonction que des individus ont pu occuper, surtout au sein des partis politiques.
> ### propriétés
année début, année fin, sources. il s'agit d'une classe temporelle (_temporal entity_). par exemple XXX

## fonction
cette classe d'objet permet de répertorier les différentes fonctions qu'occupe les individus.
> ### propriétés
définition, sources. il s'agit d'une classe objet (_persistent item_). par exemple XXX

## participation
il s'agit d'une des classes les plus centrales dans le MCD, elle permet de renseigner sur les différents participation des individus notamment dans les listes politiques, ou alors dans des commissions ou groupes de travail internes au parti politique.
> ### propriétés
année début, année fin, sources. il s'agit d'une classe temporelle (_temporal entity_). par exemple XXX

## événement
cette classe d'objet permet de répertorier les différents événements auxquels participent les individus.
> ### propriétés
définition, sources. il s'agit d'une classe objet (_persistent item_). par exemple XXX

## type
cette classe d'objet permet de répertorier les différentes typologies d'événements auxquels participent les individus.
> ### propriétés
définition, sources. il s'agit d'une classe objet (_persistent item_). par exemple XXX
