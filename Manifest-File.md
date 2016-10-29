#Manifest File
The manifest file is located in every add-on and defines it's name, UUID, type, among other things.

##Format
The entire manifest file is enclosed in a `header` element.
###Header
The header contains the following information about the add-on:
* `pack_id` - UUID of the pack, must be changed. UUIDs can be generated here: [uuidenerator.net](https://www.uuidgenerator.net/)
* `name` - the name of the add-on
* `packs_version` - the version number of the add-on, shown in add-on list
* `description` - the description of the add-on, shown in add-on list
* `modules` - modules within the add-on. Not sure what they do, but they are required.
* `dependencies` - other add-ons yours is dependent on. Usually used for resource packs that go with your add-on

###Modules
Within the `modules` element, `description` `version` `uuid` and `type` are required.
* `type` is always 'data' and is only found in behavior packs AFAIK

###Dependencies
Within the `dependencies` element, `modules` element, `description` `version` `uuid` and `type` are required.
* `type` is usually 'resources' but possibly could be 'data' (UNTESTED)