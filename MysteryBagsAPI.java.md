**static MysteryBag getBagById(String id)**

`Returns the MysteryBag object specified by id, or null if one doesn't exist.`


***


**static ItemStack getBagItem(String id)**

`Returns the Item for a specified MysteryBag, or null if the bag doesn't exist.`


***


**static File getBagConfig(String id)**

`Returns the configuration (.yml) file for the specified MysteryBag. Convert it to readable YAML with YamlConfiguration#loadConfiguration.`