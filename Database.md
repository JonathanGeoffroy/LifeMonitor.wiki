# Database

Structures of the different tables in database are described here.

# Medicine tables

## Medicine
 * id          : Integer
 * name        : String
 * shape       : String[Enum]
 * howToTake   : String[Enum]
 * dangerLevel : Integer (between 1 and 3)

## Enums

Here is the French translation for each value in Shape and HowToTake tables.

### Shape
  * Gel        : Gel 
  * Capsule    : Gélule 
  * Pills      : Comprimé
  * Ointment   : Pommade
  * Powder     : Poudre
  * Gas        : Gaz 
  * Plant      : Plante
  * Solution   : Solution
  * Pellet     : Capsule
  * Cream      : Crème
  * Liquid     : Sirop
  * Suspension : Suspension
 
### HowToTake
  * Oral                 : Orale
  * Dermal               : Cutanée
  * Intravenous          : Intraveineuse
  * Auricular            : Auriculaire
  * Intramuscular        : Intramusculaire
  * Inhaled              : Inhalée
  * Sublingual           : Sublinguale
  * Ophtalmic            : Ophtalmique
  * Perineural           : Périneurale
  * Nasal                : Nasale
  * Endotracheopulmonary : Endotrachéobronchique
