# questions de recherches et requêtes
Les dépouillements de mes fonds d'archives (principalement celui du POP et les listes électorales) m'ont permis de compléter ma base de données et d'élaborer une série de questions de recherches qui serviront de base pour mes requêtes et l'analyse des données.

## questions de recherches
* femmes au sein du parti
ces requêtes vont me permettre d'analyser les membres du POP suivant différents critères et en appliquant une question de genre et les potentielles évolutions temporelles. le but est de déterminer une sorte de "profil/parcours" des militantes. analyser aussi les adhésions tant hommes que femmes sur une période de 10ans
1. évolution des adhésions entre 1959-1973 (prendre toutes les adhésions)
cette requête permet de voir le nombre d'adhésion par genre sur une période de 15ans. séparé par période de 3ans pour regrouper les individus. 
besoin : 
> table personne
> * nom/prénom
> * ID
> * année d'adhésion
> * genre
2. répartition socio-professionnelle des militant.e.s 
cette requête permet de s'intéresser aux environnements socio-professionnelle des militant.e.s. pour voir d'une part les professions des militantes selon les types définis. et ensuite voir les types suivant les genres
besoin : 
> table personne
> * nom/prénom
> * ID
> * genre

> table travaille
> * fk_personne
> * fk_metier

> table métier
> * métier
> * fk_type_M

> table type métier
> * type métier 
3. relations familiales et conjugales 
cette requête permet de voir les liens familiaux entre les individus et définir si les femmes intègrent le parti avec/à cause de leur conjoint. cette requête peut au besoin intégrer une dimension temporelle en délimitant des périodes de 10ans (de 1944-1984, 4 périodes).
besoin : 
> table personne
> * nom/prénom
> * ID
> * année d'adhésion
> * genre

> table relation
> * fk_personne1
> * fk_personne2
> * fk_type_R

> type relation
> * type relation

* candidats et candidates
ces requêtes ont pour but d'analyser les listes électorales en fonction du genre et des catégories socio-professionnelles, afin de voir les évolutions et représentations de certaines catégories prédominantes.
1. évolution des candidatures féminines selon les époques
2. candidatures des militantes et type d'élection
3. répartition socio-professionnelle des candidat.e.s
* organes du parti
ces requêtes vont me permettre d'analyser la répartition des postes à responsabilité et surtout la participation des femmes au fil des années aux organes directeurs du parti (tant au niveau cantonal que national - pour les représentant.e.s neuchâtelois).
1. participation des militantes aux organes cantonaux et/ou de secrétariat entre 1974-1985
* militantisme externes
comme bon nombre des militant.e.s sont aussi membres de syndicats ou d'autres associations, en particulier l'UFPP, il est important de s'intéresser aux différentes affiliations des membres et s'il y a une corrélation entre des postes à responsabilité au sein de l'UFPP et au sein du POP.
1. représentation des militant.e.s syndicalistes 
2. réprésentation des membres du l'UFPP
