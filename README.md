<div align="center">

# nf_housing

**Realtor-sold houses with title deeds and shell interiors.**

By [NOTFOUND STUDIOS](https://notfoundstudio.dev)

</div>

> **In development. Not on sale yet, and features may change before release.**
>
> This repository is documentation only. It contains no source code.

Houses are listed and sold by players in the real estate job, not by a menu at the door.

## Features

- Realtor lists a property and sends a sale offer
- Title deed as an inventory item
- Cash, instalment and second hand sales
- Late payments lock the door and can lead to repossession
- Keys for friends, doorbell, house storage
- Each home in its own routing bucket
- Admin tools

## Requirements

- A FiveM server (FXServer) for GTA V
- [qbx_core](https://github.com/Qbox-project/qbx_core)
- [ox_lib](https://github.com/overextended/ox_lib)
- [ox_target](https://github.com/overextended/ox_target)
- [ox_inventory](https://github.com/overextended/ox_inventory)
- [oxmysql](https://github.com/overextended/oxmysql) with a MySQL / MariaDB database
- Interior shell models (not included)

## Commands and keys

| Input | What it does |
| --- | --- |
| `/nfhouse create <shell> <price> <address>` | Realtor: list a property |
| `/nfhouseadmin` | Admin tools |
| `/nfshell <model>` | Admin: measure the entry point of a shell |

## Documentation

- [Installation](docs/INSTALL.md)
- [Configuration](docs/CONFIGURATION.md)

**Language:** English and Turkish

---

<div align="center">

**DESIGN. BUILD. CREATE.** &nbsp;·&nbsp; [notfoundstudio.dev](https://notfoundstudio.dev)

</div>
