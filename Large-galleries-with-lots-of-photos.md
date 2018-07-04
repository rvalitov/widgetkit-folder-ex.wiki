# The Widgetkit Gallery Performance Problem
When a gallery widget has lots of photos, for example, 300 or 400, we may experience a very slow loading of the items with Widgetkit. According to my tests, this problem affects less desktop computers and Android mobile phones, but affects a lot iPhone devices. It can take about 30 - 80 seconds on iPhone from the start of page loading to display only the first thumbnail image of the gallery! It's very annoying, because until that the largest part of the web page which is supposed to be covered by the gallery is empty, so most of the time you will see a blank page:

![Slow photo gallery loading Widgetkit](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-folder-ex/images/slow-photo-gallery.jpg)

# Methods that didn't work

## Optimization of Gallery settings

Well, this is not a method actually, because I already defined a correct thumbnail dimensions to be used in the options of the widget. It is required to make sure you use low resolution thumbnails instead of full size images. So, in any case this is a must.

## Official recommendation from Yootheme

On Yootheme's Widgetkit forum there are some issues related to gallery speed, for example, in [this issue](https://yootheme.com/support/question/95203) a poor performance is reported when using 20+ images. A solution was to modify the source code of the gallery widget to avoid using `data-uk-margin` and `data-uk-grid-margin` attributes that may slow down the rendering on weak CPU. In my tests this solution didn't help me to improve the speed.

## Use of CDN for hosting images
I used [CloudFlare Pro plan](https://www.cloudflare.com/plans/pro/) which has more features and functionality that does not exist in the free plan. I enabled the following functions:

- [**Polish Image Optimization**](https://blog.cloudflare.com/introducing-polish-automatic-image-optimizati/) - automatic lossy recompression of JPEG images, losless recompression of PNG, strips all meta tags, allows to deliver WebP if the client's browser supports it. 
- [**Mirage Image Optimization**](https://www.cloudflare.com/website-optimization/mirage/) - delivers images the fastest way possible using visitor profile information (for example, reduces the image size to fit the screen dimensions, so you don't deliver a 5MP image on a small iPhone 4), reduces image loading time by streamlining all requests into one.

The cache has been cleared and after that I verified that CloudFlare reports "hit cache" status. The CDN could speed up the loading a little bit, but still it was very slow. However, the Google PageSpeed reports good results, both for mobile and desktop, but we can't trust it. 97 points of 100 for desktop:

![Gallery speed desktop](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-folder-ex/images/gallery-speed-desktop.jpg)

90 points of 100 for mobile:

![Gallery speed desktop](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-folder-ex/images/gallery-speed-mobile.jpg)

# Solution using FolderEx
The idea is to split the gallery into smaller sub galleries and show only one sub gallery at a time. Below I will show how to do it easily using FolderEx plugin. Of course you can do it without it, for example, by splitting all the images manually using _Custom_ content provider, but FolderEx offers you a more user-friendly interface and it will take less time for you than doing everything manually.

Let's assume we use Joomla (in WordPress everything should be similar). The first idea was to create a seperate page (article) for each sub gallery, for example, "Halloween Party Part I", "Halloween Party Part II", etc. But I don't like such approach, it's better to have a single article, in this case it has a single URL that you can share. Joomla allows to create multi-page articles (see [Joomla's manual](https://docs.joomla.org/Splitting_a_long_Article_into_multiple_linked_pages)). In this case when you open the article, you see a first page only, and then you can browse to other pages. Example is below:

![Joomla multi-page article example](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-folder-ex/images/multi-page-joomla.jpg)

So, all we need to do is to split the original gallery widget into smaller galleries and put each new gallery on a seperate page inside the article.

FolderEx allows to easily split the images. It has two options that help to achieve this:

- **Offset** defines how many images should be skipped from the start.
- **Max images** defines maximum number of images to load.

Let's assume we have 200 images that we want to show and split them into 50 images per page. In this case we should set the following options for the galleries:

Gallery # | Offset | Max images
------------ | ------------- | -------------
1 | 0 | 50
2 | 50 | 50
3 | 100 | 50
4 | 150 | 50

That's all. 

## Benefits
So, let's summerize the benefits of such approach:

- you have a single URL of the article that you can use and share
- you can store all the images in a single folder. As a result it's easy to add or remove the images via FTP or media manager.
- FolderEx allows you to easily configure the options how to split the images into sub galleries and you can modify these options in the future if required. 