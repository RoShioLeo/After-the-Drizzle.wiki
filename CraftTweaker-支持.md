注意事项：

- 该页仅用于[CraftTweaker](https://minecraft.curseforge.com/projects/crafttweaker)魔改支持。
- 复数形式的单词表示支持矿物词典。
- `[]`表示该格为数组模式输入/出。
- 若物品输入/出为空，请填写`null`



## 竹筛 Flat Basket

###### 添加户外配方 Add Outdoor Recipe

```ZenScript
mods.AtD.FlatBasket.addOutdoorRecipe(inputs, output);
```

###### 添加室内配方 Add Indoor Recipe

```ZenScript
mods.AtD.FlatBasket.addIndoorRecipe(inputs, output);
```

###### 添加淋雨配方 Add Wet Recipe

```ZenScript
mods.AtD.FlatBasket.addWetRecipe(inputs, output);
```

###### 添加烘焙配方 Add Bake Recipe

```ZenScript
mods.AtD.FlatBasket.addBakeRecipe(inputs, output);
```



## 石磨 Stone Mill

###### 添加普通配方 Add Recipe

```ZenScript
mods.AtD.StoneMill.addNormalRecipe(itemInputs, fluidInput, [itemOutputs], fluidOutput);
```

###### 示例1

```ZenScript
mods.AtD.StoneMill.addNormalRecipe(<minecraft:stone>, <liquid:water> * 100, [<minecraft:dye:15>, <minecraft:gravel>], <liquid:lava> * 100);
```

###### 示例2

```ZenScript
mods.AtD.StoneMill.addNormalRecipe(<minecraft:bone>, null, [<minecraft:dye:15> * 5], null);
```

###### 注：`[]`数组若为空，则填`[null]`；至少填一个，无上限，但仅前三项有效。