Shops and Vendors
NPC Vendors are specialized Static NPCs that exist to sell goods and services to players. This includes items, abilities and even services such as the Coroner or Healer.

Vendors have a ShopTemplate/ShopInstance that maintains an inventory in the form of a SaleObject. They listen for a GameRevolution to perform a Replenish.

Data Objects
SaleObject
Base object for use in the system, this object defines the cost and any prerequisites (such as Level, Race, Gender, Skill, etc).

Cost
Prerequisite
SaleItem
Derived object that defines an item that can be sold (such as a Weapon or Shield). The ID is the template ID.

ItemID
SaleAbility
Derived object that defines an ability that can be sold. The ID is the template ID.

AbilityID
SaleService
Derived object that defines a service that can be sold. A script is a lua script that is loaded and stored in memory and then executed on request.

ScriptID
Questions
Should services or abilities exact a stamina or mana cost?
Should services or abilities have a quantity limit or sale limit?