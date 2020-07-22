# Adding Item
Adding an Item is pretty simple.  
You only need to add a json file into the **{minecraft-dir}/ibo-core/items** folder.

# JSON Syntax
    {
      "name": "example_item", 
      "tab": "example_tab",
      "maxStack": 64,
      "modId": "example_mod"
    }
### name
Registry Name of the Item (has to be lower case and without spaces)  
### tab
Creative Tab / Item Group the Item appears  
### maxStack
Stack limit (ranges from)  
### modId
Is optional, changes the mod id of the item from ibo-core to the given string.  
In case you don't need that, just delete this line.