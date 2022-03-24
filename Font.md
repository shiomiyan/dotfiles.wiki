

- [M PLUS Rounded 1c (for font fallback)](https://fonts.google.com/specimen/M+PLUS+Rounded+1c?query=m+#standard-styles)
- 

**Consolas with nerdfonts**

```
cd /path/to/workspace
mkdir source_fonts
cp /mnt/c/Windows/Fonts/consola*.ttf source_fonts/
docker run -v $PWD/source_fonts:/in -v $PWD:/out nerdfonts/patcher -w -c --careful
```