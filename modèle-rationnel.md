# modèle rationnel
Le modèle rationnel developpé sur SQLite Studio a été fait en se basant sur les informations de [cette page](https://phn-wiki.ish-lyon.cnrs.fr/doku.php?id=intro_histoire_numerique:modele_logique). Le but étant de les appliquer sur le [catalogue d'information](https://github.com/Zenderl/memoire_POP/wiki/catalogue-d'information) défini pour ce wiki. cela est possible grâce au [modèle conceptuel](https://github.com/Zenderl/memoire_POP/wiki/commentaire-sur-le-mod%C3%A8le-conceptuel) qui nous a permis de mieux se représenter la base de données à mettre en place et exploiter.

* personne (_pk_personne_, nom, prenom, sexe, date_de_mort [TEXT format ISO])
* naissance (_pk_naissance_, date_naissance [TEXT format ISO]), _fk_personne_, _fk_lieu_)
* lieu (_pk_lieu_, nom, district)
* organisation (_pk_organisation_, nom, definition, niveau_politique, _fk_lieu_)
* metier (_pk_metier_, nom, definition, _fk_groupe_, _fk_personne_)
* groupe (_pk_groupe_, definition)
* parti_politique (_pk_parti_politique_, nom, definition, orientation_politique)
* liste (_pk_liste_, nom, definition, _fk_parti_politique_)
* membre (_pk_membre_, date_debut [INTEGER], date_fin [INTEGER], _fk_personne_, _fk_liste_, _fk_organisation_)