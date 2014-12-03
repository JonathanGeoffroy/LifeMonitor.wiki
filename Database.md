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
Ce champ contient la forme du médicament dont les valeurs possibles sont : 
  * Gel        : Gel 
  * Capsule    : Gélule 
  * Pills      : Comprimé
  * Ointment   : Pommade
  * Powder     : Poudre
  * Gas        : Gaz 
  * Plant      : Plante
  * Solution   : Solution
  * Pellet     : Capsule
  * Creme      : Crème
  * Liquid     : Sirop
  * Suspension : Suspension
 
###howToTake
  * Oral                 : Orale
  * Dermal               : Cutanée
  * Intravenous          : Intraveineuse
  * Auricular            : Auriculaire
  * Intramuscular        : Intramusculaire
  * Inhaled              : Inhalée
  * Sublingual           : Sublinguale
  * Opthalmic            : Opthalmique
  * Perineural           : Périneurale
  * Nasal                : Nasale
  * Endotracheopulmonary : Endotrachéobronchique
