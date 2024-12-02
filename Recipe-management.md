Each type of vehicle has its own recipe file in the `plugins/VehiclesCrafting/recipes` folder

In each of these files, the vehicle names are listed with their recipes below each of them.

The recipe format can be outlined here: https://annoying-api.srnyx.com/wiki/File-objects#recipes-

**Example of a recipe in `plugins/VehiclesCrafting/recipes/bikes.yml`:**
```yml
'BLACK':
  ingredients:
    S: GHAST_TEAR
    T: STICK
    W: BLACK_WOOL
  shape:
    - WTW
    - TST
    - WTW
```