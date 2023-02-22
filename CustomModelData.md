Examples of using a custom model
```yaml
##For a blocked task:##
locked-tasks-material: DIAMOND_AXE
nbt: '{CustomModelData:1234567}'
##For the task##
    1:
      info:
        material: DIAMOND_AXE
        nbt: '{CustomModelData:1234567}'
        name: 'name'
##for gui:##
  close:
    material: DIAMOND_AXE
    nbt: '{CustomModelData:1234567}'
    slot: 53
```
just adds nbt at the same level as material