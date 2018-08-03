**Image.py postprocessing** is a set of Python scripts which request URLs of Wiktionary scaled images (thumbs) via Mediwiki API and write them to the local MySQL database.

# Prolog or Links and ideas #

API:Imageinfo


# After parser work #

In the previous step the Wiktionary parsed database has created (see [[Setup NetBeans for parsing]]).

This database has two tables related to Wiktionary images: 'image' and 'image_meaning' (fragment of the Wiktionary parsed database):

!['image' and 'image_meaning' tables of the Wiktionary parsed database](https://raw.githubusercontent.com/componavt/wikokit/master/wikt_parser/doc/screenshots/wikt_parsed_20180631_image-meaning.png)

```
mysql$ USE ruwikt20180601_parsed
mysql$ SET NAMES binary;
mysql$ SELECT * FROM image, image_meaning WHERE image_meaning.image_id=image.id LIMIT 3 OFFSET 2097;
```

This MySQL request will show that the fields 'url', 'width' and 'height' are NULL after the work of the parser.

It is need to fill them with data from Wikimedia Commons using known 'image.filename'.

# Thumb image width parameter #

Open the configuration file ```configus.py''', edit the parameter ```THUMBWIDTH''':
```
$cd /wikokit/media_commons/image.py/src

vim configus.py
```
Default width is 220 pixels.

# Postprocessing #

Open the folder image.py, run Python file:
```
$cd /wikokit/media_commons/image.py/src

python download_images_update_db.py
```
