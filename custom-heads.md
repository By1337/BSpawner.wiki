### CustomModelData ###
Examples of using a custom model
```yaml
##For a blocked task##
locked-tasks-material: DIAMOND_AXE
nbt: '{CustomModelData:1234567}'
##For the task##
    1:
      info:
        material: DIAMOND_AXE
        nbt: '{CustomModelData:1234567}'
        name: 'name'
##for gui##
  close:
    material: DIAMOND_AXE
    nbt: '{CustomModelData:1234567}'
    slot: 53
```
just adds nbt at the same level as material

### basehead ###
```yaml

  decor:
    material: basehead-eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZDNkMTJlOGFlMzBlMzA2N2Q3MmMyZWM5ZWUyMWRmNzFjYjlhNDQwNDEzNDA3MTA1ZjBkNmUxNzE2NWEzMDllYSJ9fX0=
    name: ' '
```
[custom heads](https://minecraft-heads.com/custom-heads)

Select any head, scroll down to the "Other" section and copy the value "Value"

After that, instead of the material, put basehead- and the copied text is inserted