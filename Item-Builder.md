# How to create an Item using the ItemBuilder
There are multiple way of creating an item using the ItemBuilder.

* [The simplest Item](https://github.com/Charismara/ibo-core/wiki/Item-Builder#the-simplest-item)
* [More complex Items](https://github.com/Charismara/ibo-core/wiki/Item-Builder#more-complex-items)
* [Items with your own Item Class](https://github.com/Charismara/ibo-core/wiki/Item-Builder#items-with-your-own-item-class)

## The simplest Item
Just create a new Builder, insert your Item name and build the Item

        ItemBuilder.create("your_item_name") //Tells the Builder to start
                .build();//Tells the Builder to generate Item

or

        ItemBuilder builder = new ItemBuilder("your_item_name");
        builder.build();

This will create an no effect, 64 item stackable Item with the default Mod Id (ibocore).

## More complex Items
This isn't much more difficult than a the simplest Item.  
There are a few methods to give your Item a few more information.  

First we need to create the Builder using  

        ItemBuilder.create("your_item_name")  

or  

        ItemBuilder builder = new ItemBuilder("your_item_name");  

Now we can add all properties we want to the item.  

### Changing the Mod Id  

        builder.setModId("your_mod_id");

### Set the Creative Tab  

        builder.setCreativeTab(ItemGroup.SEARCH); //Adds the Item to the Creative Tab "Search"

### Set the Rarity 
This only affects the color of the display name
  
        builder.setRarity(Rarity.EPIC);

### Set the maximum stack size 
Goes from 1 to 64  

        builder.setMaxStackSize();


Finally we only have to build our Item.

        builder.build();

## Items with your own Item Class
Using this method you can create your own fully customized Item by creating your own Item Class and registering it using the Builder.

        ItemBuilder.create("your_item_name")
                .withItemClass(ExampleItemClass::new)
                .build();

ExampleItemClass has to extend Item!
If you use this method, the other item property methods like setCreativeTab, setRarity, setMaxStackSize won't work anymore.

## Applying textures
To apply a Texture to the Item i would recommend to use the ibo-core resource pack which automatically generate the needed folders and json files to load the texture. You only need to insert the png file into the resourcepacks\ibo-core\assets\{mod_id}\textures folder and load the resource pack in the options.

Go to your Minecraft directory
