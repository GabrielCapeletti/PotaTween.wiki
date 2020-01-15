The PotaTween Presets can be created by 
```
right clicking > Create > PotaTween > Preset
```

It is a ScriptableObject, and you can store in it all the data, the same way you use in PotaTween component.
The animation to be played, however, at this moment, must be called from code; here is an example:

```csharp
PotaTween tween = preset.Initialize(gameObject, 0);
tween.Play()
```
The `preset` object is **PotaTweenPreset** type. You should get the asset by adding it from the Unity Inspector to the variable `preset`, for example.


### Initialize(GameObject, int) : PotaTween
|type|argument|default|description|
|----|--------|-------|-----------|
|GameObject|||the gameObject to receive the PotaTween component|
|int|optional|0| the index of the animation; if two animations play at 0 they will be replaced|

