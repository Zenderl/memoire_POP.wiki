# requêtes SQL - Candidatures

ces requêtes sont actuellement proposées en format SQL, car le nettoyage des données et leur transfert sur Jupiterlab est encore en cours. Toutefois, SQL permet de proposer des outils d'analyse assez performant pour une 1e analyse quantitative. Le but de ces requêtes est de pouvoir analyser l'évolution de la participation des femmes sur les listes électorales du POP neuchâtelois entre 1961 (1e élections avec le suffrage féminin) et 1977.

## vue d'ensemble sur les candidatures
```select p.pk_personne as id, p.nom as nom, p.prenom as prenom, p.sexe as genre,  e.nom as election, l.nom as district, p2.annee as candidature FROM personne p
    join participation p2
    on (p.pk_personne=p2.fk_personne)
    join evenement e
    on (e.pk_evenement=p2.fk_evenement)
    join lieu l
    on (p2.fk_lieu=l.pk_lieu)
where election='election_parlement'
group by id
order by id asc;
```
Le résultat de la requête présente tous les individus ayant été à un moment ou l'autre candidat.e.s pour le Grand Conseil neuchâtelois. La date de candidature indiquée est celle de la première occurence, il faut réaliser une requête par année ou par individus si l'on veut disposer du nombre de candidature pour une personne, mais pour cette présentation, cela demande un travail trop conséquent (mais qui sera réalisable plus facilement avec jupyterlab) sachant que le but est de pouvoir analyser la répartition hommes/femmes.

Avec ce tableau, on peut voir que sur les 117 individus listés, seules 28 femmes ont été candidates, ce qui 23,9% des individus. On peut également relever, que les femmes sont davantages présentes dans le district de La Chaux-de-Fonds, cela peut s'expliquer par l'importance de la section dans le parti cantonal, ou alors par les différences villes-campagne (sachant que Neuchâtel vient en second dans la distribution des lieux).

Sur ces 5 élections, le POP a systématiquement présenté des candidatures féminines et réussi même dès 1961 à faire élire Margot/Marguerite Greub au Parlement cantonal, ce qui en fait une des premières femmes députées. La proportion de candidature féminine varie entre 20% et 33%, suivant les années, mais il n'y a pas une évolution linéaire. Le nombre d'élue reste également très stable, 2 femmes sont élues durant la législature 1961-1965 (Marcerlle Corswant intégrant le Grand Conseil en 1964 comme vienne-ensuite) et elles conserveront leur mandat respectivement jusqu'en 1973 et 1979. Il s'agit dans pour ces deux femmes, de militantes très actives au sein du parti et sur la scène politique locale, ce qui peut expliquer leur succès. 

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/LZender/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/LZender/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


id | nom | prenom | genre | election | district | candidature
-- | -- | -- | -- | -- | -- | --
1 | blant-mojon | colette | F | election_parlement | boudry | 1961
2 | corswant | marcelle | F | election_parlement | la_chaux-de-fonds | 1961
3 | beuret | helene | F | election_parlement | la_chaux-de-fonds | 1961
4 | greub | margot | F | election_parlement | la_chaux-de-fonds | 1961
5 | aeschlimann | jeanne-marie | F | election_parlement | le_locle | 1965
6 | huther | josette | F | election_parlement | neuchatel | 1969
8 | Eplattenier | lily | F | election_parlement | neuchatel | 1969
11 | bottani | anna | F | election_parlement | le_locle | 1977
12 | robert | eugene | M | election_parlement | neuchatel | 1957
13 | meylan | rene | M | election_parlement | neuchatel | 1957
14 | barbier | jean-louis | M | election_parlement | neuchatel | 1957
15 | lauber | marcel | M | election_parlement | neuchatel | 1953
16 | chervet | georges | M | election_parlement | neuchatel | 1953
17 | bing | gilbert | M | election_parlement | neuchatel | 1953
18 | beck | daisy | F | election_parlement | neuchatel | 1961
19 | duvanel | jean | M | election_parlement | neuchatel | 1953
20 | de_ribaupierre | rene | M | election_parlement | neuchatel | 1961
21 | sidler | louis | M | election_parlement | neuchatel | 1961
22 | castella | charles | M | election_parlement | neuchatel | 1961
23 | vernier | angele | M | election_parlement | neuchatel | 1961
24 | cachelin | georges | M | election_parlement | neuchatel | 1957
25 | gaillet | louis | M | election_parlement | neuchatel | 1961
26 | leuba | clovis | M | election_parlement | neuchatel | 1953
27 | hirschi | gerard | M | election_parlement | neuchatel | 1965
28 | pluss | esther | F | election_parlement | neuchatel | 1965
29 | de_ribaupierre | suzanne | F | election_parlement | neuchatel | 1965
30 | annen | daniel | M | election_parlement | neuchatel | 1969
31 | guillod | jacques | M | election_parlement | neuchatel | 1969
33 | leuba | pierre | M | election_parlement | neuchatel | 1969
34 | michel | paul | M | election_parlement | neuchatel | 1969
35 | payot | francois | M | election_parlement | neuchatel | 1969
36 | pingeon | gilbert | M | election_parlement | neuchatel | 1969
37 | perret-gentil | rene | M | election_parlement | neuchatel | 1953
38 | rebetez | francois | M | election_parlement | neuchatel | 1969
39 | scuri | paul | M | election_parlement | neuchatel | 1969
40 | wulser | hugues | M | election_parlement | neuchatel | 1969
41 | dind | jacques | M | election_parlement | neuchatel | 1969
42 | eggimann | chantal | M | election_parlement | neuchatel | 1973
43 | greub | andre | M | election_parlement | neuchatel | 1973
44 | emery | anne-lise | F | election_parlement | neuchatel | 1977
45 | girardet | james | M | election_parlement | neuchatel | 1977
46 | kuhn | joelle | M | election_parlement | neuchatel | 1977
47 | rollier | daisy | F | election_parlement | neuchatel | 1977
48 | schukthess | daniel | M | election_parlement | neuchatel | 1977
49 | gaberelle | jean-michel | M | election_parlement | boudry | 1977
50 | humbert | fred-alain | M | election_parlement | boudry | 1977
51 | lenoble | francoise | F | election_parlement | boudry | 1977
53 | gremaud | armand | M | election_parlement | val-de-ruz | 1969
54 | sandoz | alain | M | election_parlement | val-de-ruz | 1969
55 | vuilleumier | raymond | M | election_parlement | val-de-ruz | 1969
56 | vuilleme | gilbert | M | election_parlement | val-de-travers | 1961
57 | lagger | paul | M | election_parlement | val-de-travers | 1969
58 | troyon | ginette | F | election_parlement | val-de-travers | 1969
59 | maire | marcel | M | election_parlement | le_locle | 1957
60 | wegmuller | roger | M | election_parlement | le_locle | 1957
61 | blaser | frederic | M | election_parlement | le_locle | 1953
62 | quartier | louisette | F | election_parlement | le_locle | 1961
63 | brigadoi | alois | M | election_parlement | le_locle | 1953
64 | blaser | jean | M | election_parlement | le_locle | 1953
65 | brodars | jean | M | election_parlement | le_locle | 1961
66 | friolet | charles | M | election_parlement | le_locle | 1953
67 | huguenin | charles | M | election_parlement | le_locle | 1953
68 | huguenin | jean | M | election_parlement | le_locle | 1961
70 | donze | laurent | M | election_parlement | le_locle | 1965
71 | huguenin | micheline | F | election_parlement | le_locle | 1965
72 | quartier | marcel | M | election_parlement | le_locle | 1953
73 | emery | michel | M | election_parlement | le_locle | 1969
74 | leimburger | claude | M | election_parlement | le_locle | 1969
75 | boss | berthold | M | election_parlement | le_locle | 1973
76 | huguenin | marianne | F | election_parlement | le_locle | 1973
77 | blaser | jean-pierre | M | election_parlement | le_locle | 1977
79 | debieux | charly | M | election_parlement | le_locle | 1977
80 | guyot | jean | M | election_parlement | le_locle | 1977
81 | scheurer | thomas | M | election_parlement | le_locle | 1977
82 | corswant | andre | M | election_parlement | la_chaux-de-fonds | 1953
83 | roulet | charles | M | election_parlement | la_chaux-de-fonds | 1953
84 | steiger | jean | M | election_parlement | la_chaux-de-fonds | 1953
85 | vuilleumier | maurice | M | election_parlement | la_chaux-de-fonds | 1953
86 | costet | marcel | M | election_parlement | la_chaux-de-fonds | 1953
87 | pellaton | eugène | M | election_parlement | la_chaux-de-fonds | 1957
88 | imhof | gilbert | M | election_parlement | la_chaux-de-fonds | 1957
89 | weber | alexandre | M | election_parlement | la_chaux-de-fonds | 1953
90 | thomi | philippe | M | election_parlement | la_chaux-de-fonds | 1953
91 | beguin | albert | M | election_parlement | la_chaux-de-fonds | 1953
92 | beuret | robert | M | election_parlement | la_chaux-de-fonds | 1953
94 | broillet | etienne | M | election_parlement | la_chaux-de-fonds | 1961
95 | bruhlhart | georges | M | election_parlement | la_chaux-de-fonds | 1961
97 | gerber | christian | M | election_parlement | la_chaux-de-fonds | 1957
99 | jacot | pierre | M | election_parlement | la_chaux-de-fonds | 1961
100 | lengacher | madeleine | F | election_parlement | la_chaux-de-fonds | 1961
101 | roulet | pierre | M | election_parlement | la_chaux-de-fonds | 1961
102 | schweizer | elisabeth | F | election_parlement | la_chaux-de-fonds | 1961
103 | calame | samuel | M | election_parlement | la_chaux-de-fonds | 1961
104 | dubois | lucien | M | election_parlement | la_chaux-de-fonds | 1961
105 | hauser | alfred | M | election_parlement | la_chaux-de-fonds | 1961
106 | hirsch | pierre | M | election_parlement | la_chaux-de-fonds | 1961
107 | john | pierre | M | election_parlement | la_chaux-de-fonds | 1961
108 | kramer | jacques | M | election_parlement | la_chaux-de-fonds | 1961
109 | blant | rene | M | election_parlement | la_chaux-de-fonds | 1965
110 | dubois | andre | M | election_parlement | la_chaux-de-fonds | 1965
111 | dubois | jean-pierre | M | election_parlement | la_chaux-de-fonds | 1965
112 | froidevaux | denis | M | election_parlement | la_chaux-de-fonds | 1965
113 | gysin | yolande | F | election_parlement | la_chaux-de-fonds | 1965
114 | huguenin | gabrielle | F | election_parlement | la_chaux-de-fonds | 1965
115 | lengacher | henri | M | election_parlement | la_chaux-de-fonds | 1965
116 | roulet | genevieve | F | election_parlement | la_chaux-de-fonds | 1965
117 | berger | gerard | M | election_parlement | la_chaux-de-fonds | 1969
118 | bringolf | alain | M | election_parlement | la_chaux-de-fonds | 1973
119 | gutmann | andre | M | election_parlement | la_chaux-de-fonds | 1973
120 | santschi | walter | M | election_parlement | la_chaux-de-fonds | 1973
121 | vuilleumier | claudine | F | election_parlement | la_chaux-de-fonds | 1973
122 | berger | helene | F | election_parlement | la_chaux-de-fonds | 1977
123 | berger | pierre | M | election_parlement | la_chaux-de-fonds | 1977
124 | cerf | michele | F | election_parlement | la_chaux-de-fonds | 1977
125 | huggler | david | M | election_parlement | la_chaux-de-fonds | 1977
126 | vuille | nicole | F | election_parlement | la_chaux-de-fonds | 1977
289 | papetti | chantal | F | election_parlement | boudry | 1977



</body>

</html>

### élections cantonales 1961
``` select p.pk_personne as id, p.nom as nom, p.prenom as prenom, p.sexe as genre,  e.nom as election, l.nom as district, p2.annee as candidature FROM personne p
    join participation p2
    on (p.pk_personne=p2.fk_personne)
    join evenement e
    on (e.pk_evenement=p2.fk_evenement)
    join lieu l
    on (p2.fk_lieu=l.pk_lieu)
where election='election_parlement' and candidature='1961'
group by id
order by id asc;
```
1961 est une élection particulière dans le Canton de Neuchâtel, car il s'agit de la 1e fois que les femmes sont éligibles pour le Grand Conseil. Le POP va proposer 8 femmes sur les 40 candidat.e.s, dont les 2/3 dans le districts de La Chaux-de-Fonds. Une seule d'entre elles est élue, il s'agit de Margot/Marguerite Greub qui siégera jusqu'en 1973. Elle sera suivie en 1964, suite à la mort d'André Corswant, par Marcelle Corswant élue comme vienne-ensuite et qui conservera jusqu'en 1979.

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/LZender/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/LZender/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


id | nom | prenom | genre | election | district | candidature
-- | -- | -- | -- | -- | -- | --
1 | blant-mojon | colette | F | election_parlement | boudry | 1961
2 | corswant | marcelle | F | election_parlement | la_chaux-de-fonds | 1961
3 | beuret | helene | F | election_parlement | la_chaux-de-fonds | 1961
4 | greub | margot | F | election_parlement | la_chaux-de-fonds | 1961
18 | beck | daisy | F | election_parlement | neuchatel | 1961
19 | duvanel | jean | M | election_parlement | neuchatel | 1961
20 | de_ribaupierre | rene | M | election_parlement | neuchatel | 1961
21 | sidler | louis | M | election_parlement | neuchatel | 1961
22 | castella | charles | M | election_parlement | neuchatel | 1961
23 | vernier | angele | M | election_parlement | neuchatel | 1961
24 | cachelin | georges | M | election_parlement | neuchatel | 1961
25 | gaillet | louis | M | election_parlement | neuchatel | 1961
26 | leuba | clovis | M | election_parlement | neuchatel | 1961
37 | perret-gentil | rene | M | election_parlement | boudry | 1961
56 | vuilleme | gilbert | M | election_parlement | val-de-travers | 1961
61 | blaser | frederic | M | election_parlement | le_locle | 1961
62 | quartier | louisette | F | election_parlement | le_locle | 1961
63 | brigadoi | alois | M | election_parlement | le_locle | 1961
64 | blaser | jean | M | election_parlement | le_locle | 1961
65 | brodars | jean | M | election_parlement | le_locle | 1961
66 | friolet | charles | M | election_parlement | le_locle | 1961
67 | huguenin | charles | M | election_parlement | le_locle | 1961
68 | huguenin | jean | M | election_parlement | le_locle | 1961
82 | corswant | andre | M | election_parlement | la_chaux-de-fonds | 1961
83 | roulet | charles | M | election_parlement | la_chaux-de-fonds | 1961
84 | steiger | jean | M | election_parlement | la_chaux-de-fonds | 1961
85 | vuilleumier | maurice | M | election_parlement | la_chaux-de-fonds | 1961
94 | broillet | etienne | M | election_parlement | la_chaux-de-fonds | 1961
95 | bruhlhart | georges | M | election_parlement | la_chaux-de-fonds | 1961
97 | gerber | christian | M | election_parlement | la_chaux-de-fonds | 1961
99 | jacot | pierre | M | election_parlement | la_chaux-de-fonds | 1961
100 | lengacher | madeleine | F | election_parlement | la_chaux-de-fonds | 1961
101 | roulet | pierre | M | election_parlement | la_chaux-de-fonds | 1961
102 | schweizer | elisabeth | F | election_parlement | la_chaux-de-fonds | 1961
103 | calame | samuel | M | election_parlement | la_chaux-de-fonds | 1961
104 | dubois | lucien | M | election_parlement | la_chaux-de-fonds | 1961
105 | hauser | alfred | M | election_parlement | la_chaux-de-fonds | 1961
106 | hirsch | pierre | M | election_parlement | la_chaux-de-fonds | 1961
107 | john | pierre | M | election_parlement | la_chaux-de-fonds | 1961
108 | kramer | jacques | M | election_parlement | la_chaux-de-fonds | 1961



</body>

</html>

### élections cantonales 1965
``` select p.pk_personne as id, p.nom as nom, p.prenom as prenom, p.sexe as genre,  e.nom as election, l.nom as district, p2.annee as candidature FROM personne p
    join participation p2
    on (p.pk_personne=p2.fk_personne)
    join evenement e
    on (e.pk_evenement=p2.fk_evenement)
    join lieu l
    on (p2.fk_lieu=l.pk_lieu)
where election='election_parlement' and candidature='1965'
group by id
order by id asc;
```
En 1965, le POP propose en liste 10 femmes sur les 31 candidat.e.s, ce qui représente près de 1 personne sur 3. Les deux élues conservent leur siège. A nouveau, le district de La Chaux-de-Fonds présente la grande majorité des femmes.

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/LZender/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/LZender/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


id | nom | prenom | genre | election | district | candidature
-- | -- | -- | -- | -- | -- | --
2 | corswant | marcelle | F | election_parlement | la_chaux-de-fonds | 1965
3 | beuret | helene | F | election_parlement | la_chaux-de-fonds | 1965
4 | greub | margot | F | election_parlement | la_chaux-de-fonds | 1965
5 | aeschlimann | jeanne-marie | F | election_parlement | le_locle | 1965
19 | duvanel | jean | M | election_parlement | neuchatel | 1965
21 | sidler | louis | M | election_parlement | neuchatel | 1965
27 | hirschi | gerard | M | election_parlement | neuchatel | 1965
28 | pluss | esther | F | election_parlement | neuchatel | 1965
29 | de_ribaupierre | suzanne | F | election_parlement | neuchatel | 1965
37 | perret-gentil | rene | M | election_parlement | boudry | 1965
61 | blaser | frederic | M | election_parlement | le_locle | 1965
63 | brigadoi | alois | M | election_parlement | le_locle | 1965
64 | blaser | jean | M | election_parlement | le_locle | 1965
66 | friolet | charles | M | election_parlement | le_locle | 1965
67 | huguenin | charles | M | election_parlement | le_locle | 1965
70 | donze | laurent | M | election_parlement | le_locle | 1965
71 | huguenin | micheline | F | election_parlement | le_locle | 1965
72 | quartier | marcel | M | election_parlement | le_locle | 1965
83 | roulet | charles | M | election_parlement | la_chaux-de-fonds | 1965
84 | steiger | jean | M | election_parlement | la_chaux-de-fonds | 1965
85 | vuilleumier | maurice | M | election_parlement | la_chaux-de-fonds | 1965
94 | broillet | etienne | M | election_parlement | la_chaux-de-fonds | 1965
95 | bruhlhart | georges | M | election_parlement | la_chaux-de-fonds | 1965
109 | blant | rene | M | election_parlement | la_chaux-de-fonds | 1965
110 | dubois | andre | M | election_parlement | la_chaux-de-fonds | 1965
111 | dubois | jean-pierre | M | election_parlement | la_chaux-de-fonds | 1965
112 | froidevaux | denis | M | election_parlement | la_chaux-de-fonds | 1965
113 | gysin | yolande | F | election_parlement | la_chaux-de-fonds | 1965
114 | huguenin | gabrielle | F | election_parlement | la_chaux-de-fonds | 1965
115 | lengacher | henri | M | election_parlement | la_chaux-de-fonds | 1965
116 | roulet | genevieve | F | election_parlement | la_chaux-de-fonds | 1965



</body>

</html>

### élections cantonales 1969
``` select p.pk_personne as id, p.nom as nom, p.prenom as prenom, p.sexe as genre,  e.nom as election, l.nom as district, p2.annee as candidature FROM personne p
    join participation p2
    on (p.pk_personne=p2.fk_personne)
    join evenement e
    on (e.pk_evenement=p2.fk_evenement)
    join lieu l
    on (p2.fk_lieu=l.pk_lieu)
where election='election_parlement' and candidature='1969'
group by id
order by id asc;
```
En 1969, le POP présente 40 candidat.e.s dont 8 femmes, ce qui représente une forte diminution passant de 30% à 20% de candidatures féminines. la répartition entre les districts s'équilibrent, Chaux-de-Fonds présentant la moitié moins de candidates, au profit de Neuchâtel. On peut donc voir une dominance des candidatures féminines dans les grandes villes du Canton.

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/LZender/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/LZender/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


id | nom | prenom | genre | election | district | candidature
-- | -- | -- | -- | -- | -- | --
2 | corswant | marcelle | F | election_parlement | la_chaux-de-fonds | 1969
3 | beuret | helene | F | election_parlement | la_chaux-de-fonds | 1969
4 | greub | margot | F | election_parlement | la_chaux-de-fonds | 1969
5 | aeschlimann | jeanne-marie | F | election_parlement | le_locle | 1969
6 | huther | josette | F | election_parlement | neuchatel | 1969
8 | Eplattenier | lily | F | election_parlement | neuchatel | 1969
19 | duvanel | jean | M | election_parlement | neuchatel | 1969
21 | sidler | louis | M | election_parlement | la_chaux-de-fonds | 1969
27 | hirschi | gerard | M | election_parlement | neuchatel | 1969
29 | de_ribaupierre | suzanne | F | election_parlement | neuchatel | 1969
30 | annen | daniel | M | election_parlement | neuchatel | 1969
31 | guillod | jacques | M | election_parlement | neuchatel | 1969
33 | leuba | pierre | M | election_parlement | neuchatel | 1969
34 | michel | paul | M | election_parlement | neuchatel | 1969
35 | payot | francois | M | election_parlement | neuchatel | 1969
36 | pingeon | gilbert | M | election_parlement | neuchatel | 1969
37 | perret-gentil | rene | M | election_parlement | neuchatel | 1969
38 | rebetez | francois | M | election_parlement | neuchatel | 1969
39 | scuri | paul | M | election_parlement | neuchatel | 1969
40 | wulser | hugues | M | election_parlement | neuchatel | 1969
41 | dind | jacques | M | election_parlement | neuchatel | 1969
53 | gremaud | armand | M | election_parlement | val-de-ruz | 1969
54 | sandoz | alain | M | election_parlement | val-de-ruz | 1969
55 | vuilleumier | raymond | M | election_parlement | val-de-ruz | 1969
57 | lagger | paul | M | election_parlement | val-de-travers | 1969
58 | troyon | ginette | F | election_parlement | val-de-travers | 1969
61 | blaser | frederic | M | election_parlement | le_locle | 1969
63 | brigadoi | alois | M | election_parlement | le_locle | 1969
64 | blaser | jean | M | election_parlement | le_locle | 1969
70 | donze | laurent | M | election_parlement | le_locle | 1969
73 | emery | michel | M | election_parlement | le_locle | 1969
74 | leimburger | claude | M | election_parlement | le_locle | 1969
83 | roulet | charles | M | election_parlement | la_chaux-de-fonds | 1969
84 | steiger | jean | M | election_parlement | la_chaux-de-fonds | 1969
94 | broillet | etienne | M | election_parlement | la_chaux-de-fonds | 1969
101 | roulet | pierre | M | election_parlement | la_chaux-de-fonds | 1969
109 | blant | rene | M | election_parlement | la_chaux-de-fonds | 1969
111 | dubois | jean-pierre | M | election_parlement | la_chaux-de-fonds | 1969
115 | lengacher | henri | M | election_parlement | la_chaux-de-fonds | 1969
117 | berger | gerard | M | election_parlement | la_chaux-de-fonds | 1969



</body>

</html>

### élections cantonales 1973
``` select p.pk_personne as id, p.nom as nom, p.prenom as prenom, p.sexe as genre,  e.nom as election, l.nom as district, p2.annee as candidature FROM personne p
    join participation p2
    on (p.pk_personne=p2.fk_personne)
    join evenement e
    on (e.pk_evenement=p2.fk_evenement)
    join lieu l
    on (p2.fk_lieu=l.pk_lieu)
where election='election_parlement' and candidature='1973'
group by id
order by id asc;
```
En 1973, le POP propose 24 candidat.e.s dont 5 femmes, ce qui représente une légère augmentation de la proportion hommes/femmes (environ 25%). Toutefois Margot/Marguerite Greub n'est pas réélue pour un nouveau mandat et Marcelle Corswant reste donc la seule femme élue du parti.

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/LZender/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/LZender/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


id | nom | prenom | genre | election | district | candidature
-- | -- | -- | -- | -- | -- | --
2 | corswant | marcelle | F | election_parlement | la_chaux-de-fonds | 1973
4 | greub | margot | F | election_parlement | la_chaux-de-fonds | 1973
8 | Eplattenier | lily | F | election_parlement | neuchatel | 1973
21 | sidler | louis | M | election_parlement | la_chaux-de-fonds | 1973
27 | hirschi | gerard | M | election_parlement | neuchatel | 1973
33 | leuba | pierre | M | election_parlement | neuchatel | 1973
41 | dind | jacques | M | election_parlement | neuchatel | 1973
42 | eggimann | chantal | M | election_parlement | neuchatel | 1973
43 | greub | andre | M | election_parlement | neuchatel | 1973
61 | blaser | frederic | M | election_parlement | le_locle | 1973
64 | blaser | jean | M | election_parlement | le_locle | 1973
75 | boss | berthold | M | election_parlement | le_locle | 1973
76 | huguenin | marianne | F | election_parlement | le_locle | 1973
84 | steiger | jean | M | election_parlement | la_chaux-de-fonds | 1973
94 | broillet | etienne | M | election_parlement | la_chaux-de-fonds | 1973
101 | roulet | pierre | M | election_parlement | la_chaux-de-fonds | 1973
109 | blant | rene | M | election_parlement | la_chaux-de-fonds | 1973
111 | dubois | jean-pierre | M | election_parlement | la_chaux-de-fonds | 1973
115 | lengacher | henri | M | election_parlement | la_chaux-de-fonds | 1973
117 | berger | gerard | M | election_parlement | la_chaux-de-fonds | 1973
118 | bringolf | alain | M | election_parlement | la_chaux-de-fonds | 1973
119 | gutmann | andre | M | election_parlement | la_chaux-de-fonds | 1973
120 | santschi | walter | M | election_parlement | la_chaux-de-fonds | 1973
121 | vuilleumier | claudine | F | election_parlement | la_chaux-de-fonds | 1973



</body>

</html>


### élections cantonales 1973
``` select p.pk_personne as id, p.nom as nom, p.prenom as prenom, p.sexe as genre,  e.nom as election, l.nom as district, p2.annee as candidature FROM personne p
    join participation p2
    on (p.pk_personne=p2.fk_personne)
    join evenement e
    on (e.pk_evenement=p2.fk_evenement)
    join lieu l
    on (p2.fk_lieu=l.pk_lieu)
where election='election_parlement' and candidature='1973'
group by id
order by id asc;
```
En 1977, le POP présente 10 femmes sur ses 30 candidat.e.s, ce qui équivaut de nouveau à 1/3 de participation féminine. l'équilibre entre les Montagne et le littoral est assez stable avec une répartition 50/50 des candidatures.

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/LZender/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/LZender/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


id | nom | prenom | genre | election | district | candidature
-- | -- | -- | -- | -- | -- | --
2 | corswant | marcelle | F | election_parlement | la_chaux-de-fonds | 1977
8 | Eplattenier | lily | F | election_parlement | neuchatel | 1977
11 | bottani | anna | F | election_parlement | le_locle | 1977
27 | hirschi | gerard | M | election_parlement | neuchatel | 1977
41 | dind | jacques | M | election_parlement | neuchatel | 1977
44 | emery | anne-lise | F | election_parlement | neuchatel | 1977
45 | girardet | james | M | election_parlement | neuchatel | 1977
46 | kuhn | joelle | M | election_parlement | neuchatel | 1977
47 | rollier | daisy | F | election_parlement | neuchatel | 1977
48 | schukthess | daniel | M | election_parlement | neuchatel | 1977
49 | gaberelle | jean-michel | M | election_parlement | boudry | 1977
50 | humbert | fred-alain | M | election_parlement | boudry | 1977
51 | lenoble | francoise | F | election_parlement | boudry | 1977
61 | blaser | frederic | M | election_parlement | le_locle | 1977
74 | leimburger | claude | M | election_parlement | le_locle | 1977
75 | boss | berthold | M | election_parlement | le_locle | 1977
77 | blaser | jean-pierre | M | election_parlement | le_locle | 1977
79 | debieux | charly | M | election_parlement | le_locle | 1977
80 | guyot | jean | M | election_parlement | le_locle | 1977
81 | scheurer | thomas | M | election_parlement | le_locle | 1977
84 | steiger | jean | M | election_parlement | la_chaux-de-fonds | 1977
94 | broillet | etienne | M | election_parlement | la_chaux-de-fonds | 1977
117 | berger | gerard | M | election_parlement | la_chaux-de-fonds | 1977
118 | bringolf | alain | M | election_parlement | la_chaux-de-fonds | 1977
122 | berger | helene | F | election_parlement | la_chaux-de-fonds | 1977
123 | berger | pierre | M | election_parlement | la_chaux-de-fonds | 1977
124 | cerf | michele | F | election_parlement | la_chaux-de-fonds | 1977
125 | huggler | david | M | election_parlement | la_chaux-de-fonds | 1977
126 | vuille | nicole | F | election_parlement | la_chaux-de-fonds | 1977
289 | papetti | chantal | F | election_parlement | boudry | 1977



</body>

</html>

