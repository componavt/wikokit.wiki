**Image.py postprocessing** is a set of Python scripts which request URLs of Wiktionary scaled images (thumbs) via Mediwiki API and write them to the local MySQL database. Links (URLs) point to Wikimedia Commons site.

# Prolog or Links and ideas #

[API:Imageinfo](https://www.mediawiki.org/wiki/API:Imageinfo) ‒ gets image information for any titles in the image namespace.

For example, get default image information for `File:Jeanne Labourbe 1977.jpg` from Commons. 
* [api.php?action=query&titles=File:Jeanne Labourbe 1977.jpg&prop=imageinfo&iiprop=url&iiurlwidth=220](https://commons.wikimedia.org/w/api.php?action=query&titles=File:Jeanne%20Labourbe%201977.jpg&prop=imageinfo&iiprop=url&iiurlwidth=220) /[try in ApiSandbox](https://commons.wikimedia.org/wiki/Special:ApiSandbox#action=query&format=json&prop=imageinfo&iiprop=timestamp%7Cuser%7Curl&iiurlwidth=220)/

Given parameters: `title` and `iiurlwidth` (that is a width of thumb). The `title` of an image was extracted from Wiktionary and stored to the table `image`. 

Values of two parameters should be extracted from image information: `thumburl` and `thumbheight`.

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

Open the configuration file `configus.py`, edit the parameter `THUMBWIDTH`:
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

During the postprocessing you can calculate the number of images with filled property `url` via this request:
```
mysql> SELECT COUNT(*) FROM image, image_meaning WHERE image_meaning.image_id=image.id AND url IS NOT NULL;
```