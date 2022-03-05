To enable, set the `Enable Tours` option to true .
Each image on the site will automatically have a slide in the tour. You can open the tour by clicking on the fullscreen icon when hovering over any image.
MediaWiki allows adding some options to images, separated by the bar | character:
WikiPublisher uses two options class and alt , you'll use them for an image like this:

`[[File:Image.png|alt=The Perfect Image|class=Next Page#IdBeforeSecondImage]]`

* `alt` : You can set the title shown in the slide above image. This will also be used as the caption of the image in the generated book.
Setting this to "empty" will remove the caption for this image entirely in the generated book, and display the image without any title in the slide.
* `class` : This allows you to link to where the next button in the slide tour leads to.

By default, the next button will lead to the next image on the page. For the last image on the page, no next button will be displayed.
This option allows you to customize that: You can add any page name in the class option, and reference any specific image on that page by adding the image id after the # character.

For example: `class=Next Page#IdBeforeSecondImage`

The default is a special id `~header`, which lets you link to the first image on that page.
If an image doesn't have an id, you can use the id of the container right before that image.
