# requêtes SQL - Candidatures

ces requêtes sont actuellement proposées en format SQL, car le nettoyage des données et leur transfert sur Jupiterlab est encore en cours. Toutefois, SQL permet de proposer des outils d'analyse assez performant pour une 1e analyse quantitative. Le but de ces requêtes est de pouvoir analyser l'évolution de la participation des femmes sur les listes électorales du POP neuchâtelois entre 1961 (1e élections avec le suffrage féminin) et 1977.

## vue d'ensemble sur les candidatures
select p.pk_personne as id, p.nom as nom, p.prenom as prenom, p.sexe as genre,  e.nom as election, l.nom as district, p2.annee as candidature FROM personne p
    join participation p2
    on (p.pk_personne=p2.fk_personne)
    join evenement e
    on (e.pk_evenement=p2.fk_evenement)
    join lieu l
    on (p2.fk_lieu=l.pk_lieu)
where election='election_parlement'
group by id
order by id asc;