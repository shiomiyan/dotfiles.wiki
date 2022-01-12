## Consolas with nerdfonts

```
cd /path/to/workspace
mkdir source_fonts
cp /mnt/c/Windows/Fonts/consola*.ttf source_fonts/
docker run -v $PWD/source_fonts:/in -v $PWD:/out nerdfonts/patcher -w -c --careful
```