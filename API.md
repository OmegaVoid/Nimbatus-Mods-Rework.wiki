# API Doc

## Functions

### BindableDronePart

```
void AddKeyBindings(params KeyBinding[] keys)
```
Adds the given Input Keybindings to a BindableDronePart

```
void RemoveKeyBindings(params KeyBinding[] keys)
```
Removes the given Input Keybindings to a BindableDronePart

### SensorParts

```
void AddEventBindings(params KeyBinding[] keys)
```
Adds the given Output Keybindings to a SensorPart

```
void RemoveEventBindings(params KeyBinding[] keys)
```
Removes the given Output Keybindings from a SensorPart


### AssetBundleModule

```
void Load(String name)
```

Loads the Asset bundle with the name _name_ and adds it into `Dictionary<String, AssetBundle> AssetBundleModule.AssetBundles`

Throws `FileLoadException` when the AssetBundle isn't found

```
void Unload(String name, bool unloadAllLoadedObjects)
```

Unloads the Assetbundle with the name _name_ from inside `Dictionary<String, AssetBundle> AssetBundleModule.AssetBundles`

Throws `NullReferenceException` when the AssetBundle isnt in the Dictionary

```
GameObject LoadPrefabFrom(String name, String assetName)
```

Loads the Prefab with the name _assetName_ from the AssetBundle _name_ in the AssetBundles Dictionary and returns it

Throws `TypeLoadException` when the Prefab doesn't exist