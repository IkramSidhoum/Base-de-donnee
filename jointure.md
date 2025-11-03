l'exercice de jointure 

select count(*) as NB_lecturs_Ottawa
from Lecteur l , Adresse_lecteur a
where l.ID_adresse_lecteur = a.ID_adresse_lecteur
and Ville = 'Ottawa'

SELECT COUNT(*) AS Nombre_Maisons_Canada
FROM Maison_edition M ,  Adresse_maison_edition A
where M.ID_adresse_maison_edition = A.ID_adresse_maison_edition
and A.Pays = 'Canada';

SELECT Ville, COUNT(ID_lecteur) AS Nombre_Lecteurs
FROM Lecteur L ,  Adresse_lecteur A
where L.ID_adresse_lecteur = A.ID_adresse_lecteur
GROUP BY Ville; ====> on peux aussi faire a.Ville , si ville existe dans les deux tables Lecture et Adress_lecture 

SELECT L.Titre
FROM Livres L , Categorie C
where L.ID_categorie = C.ID_categorie
and  C.Nom_categorie = 'Informatique';
