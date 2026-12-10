Кастомные предметы (Черновик)
-----------------------------

**Раздел в разработке:** подробное руководство по `item`-скриптам, крафтам, лору, механизмам и флагам предметов.

### Пример скрипта

```dscript_green
my_item:
    type: item
    material: stick
    display name: <&[item]>Fancy stick!
    lore:
    - <&[lore]>So fancy.
```

Выдать предмет в игре: `/ex give my_item`.

Цвета `<&[item]>` и `<&[lore]>` берутся из `Denizen/config.yml`.

### Техническая документация

- [Контейнеры Item-скриптов](https://denizenm-meta.middlexen.dev/Docs/Languages/item%20script%20containers)
- [Контейнеры Book-скриптов](https://denizenm-meta.middlexen.dev/Docs/Languages/book%20script%20containers)
