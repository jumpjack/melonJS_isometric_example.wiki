Original sources contains these files:
- space1999.txt - tiles used in each room
- tileset.txt - filenams of the files

Format of **space1999.txt**:
- X, Y, Layer, TILENAME | TILEFLAGS

Format of **tileset.txt**:
-  TILENAME filename.bmp maskname.bmp

Procedure used to port the Space1999 tileset to Tiled:
- Convert all .bmp images to .png images, because .bmp does not support transparency and requires masking, while .png supports transparent color
- Normalize the size of all images to 24 pixel, because original are sometimes 12 pixel large and other times 24 pixel large, but Tiled require one singole width
- Merge main .bmp file and mask .bmp file  into one single .png file with transparency
- Import all .png images as a new tileset in Tiled **(TBW descrizione)**
- Export Tiled tileset as .json file "**s1999tileset.json**"

Now we have 3 files:
 - space1999.txt
 - tileset.txt
 - s1999tileset.json

By merging and processing these files, we can obtain a game map in Tiled format. [oric2tileset.html]https://github.com/jumpjack/Space1999Adventure/blob/main/oric2tileset.html) file is used to do this.
