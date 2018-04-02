## Task List for Entity Generation

List of task to complete for a working version of the Entity system for the ntmeta module.

### Outline 

Have a completed work-flow of entities.xml -> Entity object creation (in db) -> EntityGroup model generation / Effect inference system (so EffectInstances can be created and attached to objects+actions) -> EntityGroupProperty model (used along with EntityGroups to generate ntgame models from Entities) -> EntityRelationship generation (attach EntityGroup representations in ntgame with ntgame Game Models (Province, Army, Infrastructure etc.)

### Workflow

$ generate_entities.py -> read xml and generate entity objects and groups in the DB.
$ generate_models.py -> from entites, generate model code for EntityGroups (resource, units etc.) in ntgame.

Note: EntityGroups can have extra properties added to them via the UI before models are generated (or re-generated). It isn't planned to have these properties be part of the core XML initially.

$ create_relationships.py -> (initially) read relationships between Entities or Entity Groups and Game Models from relationships.xml and generate many-to-many models.

At this point the DB for ntgame could be created and a working system (as far as Game Models and their properties) should exist.

### Task List

1. Create script that parses XML and builds Entity objects and saves them to the DB (simple).
2. Create EntityGroups from pre-definied Enum values from Entity.EntityType in DB (simple).
3. For each EntityGroup in the DB, generate model code (with properties) for ntgame objects (medium).




