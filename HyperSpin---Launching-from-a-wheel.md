Refer to [CLI options] (https://github.com/pietie/HyperSearch/wiki/CLI-options "CLI options") for all the CLI options available.

## From main wheel

If you want to launch HyperSearch from the main wheel, create a new main wheel entry without a sub-wheel.

Make sure your settings match up with the following.

```ini
[exe info]
path=c:\HyperSearch\
exe=HyperSearch.exe
parameters=-search
pcgame=true
winstate=HIDDEN
hyperlaunch=false
```

## From a sub-wheel

Create a main wheel, e.g. "HyperSearch" and include a sub-wheel.

Settings for the main wheel need to look something like this:

```ini
[exe info]
path=c:\HyperSearch\
rompath=
userompath=false
exe=HyperSearch.exe
romextension=
parameters=
searchsubfolders=false
pcgame=false
winstate=HIDDEN
hyperlaunch=false
```

You game database XML needs to look something like this:

```xml
<menu>
  <game name="-search">
    <description>Full search</description>
  </game>
  <game name="-genre">
    <description>Genre</description>
  </game>
  <game name="-fav">
    <description>Favourites</description>
  </game>
  <game name="-settings">
    <description>Settings</description>
  </game>
</menu>
```