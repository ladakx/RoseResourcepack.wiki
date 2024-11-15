
## Commands:
* /roserp texture <pack> <pack2> - apply resourcepack
* /roserp texture <player> <pack> <pack2>- apply a resource pack to another player
* /roserp reset - reset all resourcepacks
* /roserp reset <pack> - reset resourcepack
* /roserp reset <player> - reset all resourcepacks to another player
* /roserp reset <player> <pack> - reset resourcepack to another player
* /roserp zip <pack> - pack the resource pack files into a zip archive
* /roserp zip all - pack all resourcepack into zip archives
* /roserp reload - reload plugin
* /roserp help - view command help


## Permissions:
* roserp.* - all permissions
* roserp.commands.* - all commands permissions
* roserp.commands.reload - reload plugin
* roserp.commands.help - view player command help
* roserp.commands.help.admin - view admin command help
* roserp.commands.zip - packing a resource pack into an archive
* roserp.commands.texture - apply resourcepack
* roserp.commands.texture.other - apply a resource pack to another player
* roserp.commands.reset - reset resourcepack
* roserp.commands.reset.other - reset resourcepack to another player

## Plugin Hierarchy
```
plugin
├── .cache                 # Cached data for the plugin
├── lang                   # Language files
│   ├── en.yml             # English language
│   ├── ru.yml             # Russian language
│   ├── ua.yml             # Ukraine language
│   └── ...                # Other language files
├── resourcepacks          # Resource packs
│   ├── pack1
│   │   └── pack1.zip      # Resource pack archive generated
│   ├── pack2
│   │   └── pack2.zip      # Resource pack archive generated
│   └── ...                # Other resource packs
└── config.yml             # Plugin configuration file
```

# [Config](https://github.com/ladakx/RoseResourcepack/wiki/Config)