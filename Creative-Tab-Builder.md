# All Methods are called in the Mod Constructor (the thing with @Mod).
# How to create an ItemGroup using the ItemGroupBuilder
* [Simplest method](https://github.com/Charismara/ibo-core/wiki/Creative-Tab-Builder#simplest-method)  
* [ItemGroup with Icon](https://github.com/Charismara/ibo-core/wiki/Creative-Tab-Builder#itemgroup-with-icon)  
* [ItemGroup with Search Bar](https://github.com/Charismara/ibo-core/wiki/Creative-Tab-Builder#itemgroup-with-search-bar)  

## Simplest method
You only have to create the Builder, give the ItemGroup a label (this happens while creating the Builder) and build the ItemGroup.

        ItemGroupBuilder builder = new ItemGroupBuilder("your_item_group");
        builder.build();

or in one line

        ItemGroupBuilder.create("your_item_group").build();

## ItemGroup with Icon
This is not much harder than the simplest ItemGroup.  
You only need to call a method before building.  

        ItemGroupBuilder builder = new ItemGroupBuilder("your_item_group");
        builder.setIcon(Items.TNT);
        builder.build();

or in one line

        ItemGroupBuilder.create("your_item_group").setIcon(Items.TNT).build();

## ItemGroup with Search Bar
This is not much harder than the simplest ItemGroup.  
You only need to call a method before building.  

        ItemGroupBuilder builder = new ItemGroupBuilder("your_item_group");
        builder.hasSearchBar();
        builder.build();

or in one line

        ItemGroupBuilder.create("your_item_group").hasSearchBar().build();