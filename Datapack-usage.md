## Creating a Datapack

To create a datapack you can follow [this guide](https://minecraft.wiki/w/Tutorials/Creating_a_data_pack).  
Make sure you put all the required files under the same namespace for them to be recognized.

### Usage with a mod

However, if you're creating a mod, you should just put your files under `resources/data/mod_id/`.  
If you'd rather have the SSP-related datapack toggleable by the user, you can leverage [Cobweb static datapack API](https://github.com/Crystal-Nest/cobweb/wiki/Common-API#static--dynamic-resource-packs).

## Custom Dimension

A custom dimension is created via a single JSON file, and it defines world generation.  
You can use [this generator](https://misode.github.io/dimension/) to create your own.

If you are adding portals for an existing dimension, you can skip this step.

## Custom Dimension Type

A custom dimension type is created via a single JSON file, and it defines dimension properties, for example whether beds work.  
You can use [this generator](https://misode.github.io/dimension-type/) to create your own.

If you are adding portals for an existing dimension, or your custom dimension uses a predefined dimension type, you can skip this step.

If you want to tweak the travel ratio of your dimension (e.g., create a fast travel or pocket dimension), you can follow this _extremely_ easy [guide](https://github.com/Crystal-Nest/server-sided-portals/issues/5#issuecomment-2741757999).  
It's just a matter of setting a field in your dimension type JSON file.

## Custom Portal Frame

A portal frame consists of the blocks around the actual portal that allow its formation.  
To define which blocks your custom portal frame can be made of you just have to create a [block tag](https://minecraft.wiki/w/Tag#Block_tags).  
Each block listed in your block tag can be used to create your custom portal frame interchangeably. Also, when the game automatically creates one of your custom portals, each block will be chosen randomly from the block tag.

The tag must be located under the same namespace as the dimension, and its name needs to be `dimension_portal_frame`, where `dimension` is the dimension name.

## Custom Portal Igniter

A Nether portal lights up with fire. For example, using flint and steel, a fire charge, or tricks with wood and lava are all viable methods of lighting up a Nether portal.  
By default, any custom portals will work in the same way. However, you might wish to force a specific item (or set of) to light up your custom portals.  
For this reason, you can optionally define an item tag to specify which items are required to light up your custom portals.  
Be aware that, if your item tag is present and non-empty, then lighting up your custom portals by normal means (fire) won't be possible anymore.

The tag must be located under the same namespace as the dimension, and its name needs to be `dimension_portal_igniter`, where `dimension` is the dimension name.