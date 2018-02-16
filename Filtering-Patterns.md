# What is filtering?
One of the key features of the FolderEx is the filtering option. It allows to select only desired images from a specified folder. Such approach allows:

* to store a full photo album in a single folder without splitting it into subfolders;
* use the same folder as a content source for different widgets.

# Filtering patterns
## RegExp
The filtering pattern is used to match the desired files inside the folder. It allows to select only some files from the folder. The pattern is defined as a RegExp ([Regular Expression](https://en.wikipedia.org/wiki/Regular_expression)) - a powerful tool for matching data. If a filtering pattern is not defined, then a standard pattern is used that matches to all files with the following extensions:

* jpg
* jpeg
* gif
* png

The RegExp must be in PHP-compatible format (PCRE), [read more](http://php.net/manual/en/pcre.pattern.php). It is recommended to validate the RegExp before you use it on your website, please have a look at this free [online tool](https://regex101.com/).

## RegExp Examples
Below are some examples of the RegExp.

Description | RegExp Pattern
----------- | -------------
Default pattern (any PNG, JPEG and GIF images) | <code>/\.(jpg&#124;jpeg&#124;png&#124;gif)$/i</code>
PNG images only | <code>/\.png$/i</code>
JPEG images only | <code>/\.(jpg&#124;jpeg)$/i</code>
Images that contain the word `fire` (case-insensitive) in their file name | <code>/fire[^\/\\]*\.(jpg&#124;jpeg&#124;png&#124;gif)$/i</code>
