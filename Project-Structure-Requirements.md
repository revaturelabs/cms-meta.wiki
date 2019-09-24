# Link Entity Requirement

The Link table in the database is a "through" table, not a "join" table. This means that it's purpose is to BOTH connect a content to a module AND provide context for that relationship. This necessitates the Link Entity in the server and the Link model in the front end. This contextual relationship is a direct requirement from the product owner.

***

# Module Hierarchy Requirement

The module hierarchy that is required for this project consists of a module having explicitly defined parent modules and children modules. A module can have multiple parents and multiple children. This structure is a direct requirement from the product owner.

***

# Single Module per Subject Requirement

For each subject, there exists only one module. So if we have a Java module with a child module of Testing and a C# module with a child module of Testing, these two testing modules are actually one single module. One module per subject is a direct requirement from the product owner.

***

# Deleting Modules

There are three options when deleting modules. 
* The first is deleting the module and not deleting any content. 
* The second is deleting the module and any content that only has that module as a tag. 
* The third is deleting a module and any content that has that module as a tag.