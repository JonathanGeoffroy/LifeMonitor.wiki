Les structures des tables de la base de données seront définies ici.

#Medicine
La table contenant les médicaments est composée des champs : 
 * id          : identifiant du médicament (Integer)
 * name        : Nom du médicament (String) 
 * shape       : La forme du médicament (String[Enum])
 * howToTake   : La voie d'administration (String[Enum])
 * dangerLevel : Niveau de dangerosité (Integer entre 1 et 3)

##Enumérations 
###shape 
     
 