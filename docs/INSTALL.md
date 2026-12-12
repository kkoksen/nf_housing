# Installing nf_housing

> In development. Not on sale yet, and features may change before release.

## Before you start

- A FiveM server (FXServer) for GTA V
- [qbx_core](https://github.com/Qbox-project/qbx_core)
- [ox_lib](https://github.com/overextended/ox_lib)
- [ox_target](https://github.com/overextended/ox_target)
- [ox_inventory](https://github.com/overextended/ox_inventory)
- [oxmysql](https://github.com/overextended/oxmysql) with a MySQL / MariaDB database
- Interior shell models (not included)

Start every required resource **before** `nf_housing` in `server.cfg`.

## Steps

1. Download your copy after purchase and unzip it.
2. Put the `nf_housing` folder into your server's `resources` folder. Do not rename it.
3. Import `install/nf_housing.sql`.
4. Add the item from `install/items.lua` to ox_inventory.
5. Add it to `server.cfg`, after its requirements:

   ```cfg
   ensure nf_housing
   ```
6. Adjust `config.lua` if needed, restart the server and reconnect.

## If something does not work

- Check the server console for errors while the resource starts.
- Press **F8** in game and look for red lines.
- Make sure the folder name is exactly `nf_housing` and the requirements are running.

[Back to the overview](../README.md)
