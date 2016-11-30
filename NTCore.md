_This is purely an idea for the future. It would allow us to separate game specific objects such as Kingdoms, Provinces etc. from the meta stuff like rules. It would also allow us to work with the meta stuff separately when performing actions from newtopia server application._

NtCore is the underlying framework of the game. It determines all the games rules and allows anything about the game to be changed via the Admin screen.

There are three main models:

* Game Rules
* Networth Values
* Race Changes

#### Game Rules

A simple model that is essentially just rule_name, value, description. 

#### Networth Values

Each property of a province is mapped directly to a net-worth value. Initially the only way to ensure these are linked is via (sanity) auto tests. Therefore every-time there is a new property added a net-worth value must be manually entered into the DB. This includes any properties of objects owned by a province, such as science, build and army.

#### Race Rules

Race specific rules are essentially just game rules that have a race ID attached. They over-ride game rules so therefore the rule 'tag' must match (the description can and should be different). Attaching a race will only work if we're able to 'speak' across apps when creating models. Otherwise the rules will have to be created 