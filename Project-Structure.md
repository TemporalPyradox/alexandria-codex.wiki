Each Project within the Alexandria Codex is a database with a metadata front end that's used to present its contents.

Game entities such as characters or items are assembled as metadata from various components represented by database tables.

For example, a character may be made up of a stats component, an inventory, faction allegiance and special abilities. Each of these would be an entry in their respective tables, but displayed together as part of a single entity.

These entities would be recursive - with each being able to be used as a component in another entity.

An entity table could define a specific value of data, reference a data value from elsewhere, make a reference to a componant or offer a choice of one or more options from a list of specified components. Ideally, choices should be customizable based on specified rules.

For example, a character has 10 Strength (specified value) giving them a carrying capacity of Strength*2+10=30 (referencing data from elsewhere excel style), and a selection of skills (reference to a specific component). They can also chose a class between Wizard, Rogue, Fighter or Barbarian (choice from a list of specified components). The Barbarian option is only available because the character has >=10 Strength (specified rule) otherwise it would not be a valid choice.

So each entity needs not only a table of possible values, but each column in that table needs to have a form of validation that defines the kinds of inputs it can have. That means we need to differentiate between viewing an entity and editing it.

The workspace should be broken up into different windows for this - the tree view as a sidebar and the entity workspace as the rest of the page. Ideally that workspace can be split to view multiple entities in sub-windows, but that's an extra thing. It would also be good to have customizable mouse-over tooltips for each entity, which display specific values according to a template.

Display templates for entities would be fairly important, as they would inform how the "view entity" mode would display their information.

So the tree view needs the following actions: Create entity, Sort entities (groups them by componant value, entries without that component are ungrouped), Expand/Collapse group, 
And each entity needs the following actions: View, Edit, Appearance, Enable Tooltip, Tooltip Appearance, Delete, Duplicate

Once that's done we can work on things like markup for displays or viewing/editing permissions.