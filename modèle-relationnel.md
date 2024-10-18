# modèle rationnel
Le modèle rationnel developpé sur SQLite Studio a été fait en se basant sur les informations de [cette page](https://phn-wiki.ish-lyon.cnrs.fr/doku.php?id=intro_histoire_numerique:modele_logique). Le but étant de les appliquer sur le [catalogue d'information](https://github.com/Zenderl/memoire_POP/wiki/catalogue-d'information) défini pour ce wiki. cela est possible grâce au [modèle conceptuel](https://github.com/Zenderl/memoire_POP/wiki/commentaire-sur-le-mod%C3%A8le-conceptuel) qui nous a permis de mieux se représenter la base de données à mettre en place et exploiter.

* personne (_pk_personne_, nom, prenom, sexe, date_de_mort [TEXT format ISO], sources)
* naissance (_pk_naissance_, date_naissance [TEXT format ISO], sources, _fk_personne_, _fk_lieu_)
* lieu (_pk_lieu_, nom, district, sources)
* metier (_pk_metier_, nom, definition, sources, _fk_type_M__, _fk_personne_)
* type (_pk_type_M_, definition, sources)
* membre (_pk_membre_, annee_debut [INTEGER], annee_fin [INTEGER], sources, _fk_personne_, _fk_organisation_)
* organisation (_pk_organisation_, nom, definition, niveau_politique, sources, _fk_lieu_)
* appartenance (_pk_appartenance_, date_debut [INTEGER], date_fin [INTEGER], sources, _fk_personne_)
* groupe (_pk_groupe_, nom, definition, sources, _fk_appartenance_)
* type (_pk_type_G_, nom, definition, sources, _fk_groupe_)
* exercice (pk_exercice_, annee_debut [INTEGER], annee_fin [INTEGER], sources, _fk_appartenance_, _fk_fonction_)
* fonction (pk_fonction_, nom, definition, sources)
* participation (_pk_participation_, annee_debut [INTEGER], annee_fin [INTEGER], sources, _fk_personne_, _fk_lieu_)
* evenement (_pk_evenement_, nom, definition, sources, _fk_participation_)
* type (_pk_type_E_, nom, definition, sources, _fk_evenement_)