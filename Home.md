# Joomla Content - Automatic Intro Image plugin
This is the Content - Automatic Intro Image plugin for Joomla 3.2+.

This plugin automatically create a resized version of the full size article image and set it as the intro image. Simply enable the plugin, set parameters and let blank the intro image field when saving the article.

Automatic Intro Image needs IMagick php module to be installed and enabled on your Joomla server.

## Usage
After you set plugin parameters and enable plugin, simply add an image in the **full size article image** field and left blank the **intro image** field. The thumbnail image will be automatically created with the desired size and suffix and it will be inserted in the **intro image** field.

If you later want to change your images, please be advised that:
* if something is set in the **intro image** field (either manually or for a previous plugin run), no image will be generated and no change will happen to the field. You need to blank the field by the "X" button.
* if a thumbnail image with the same name already exists, the image will not be overwritten (but the **intro image** field will be populated if blank).
* thumbnail image is only generated when saving the article, so if you change plugin settings all images already generated will not be automatically changed.

## Parameters
**Width of resized image**

The width of the resized image. If **maintain aspect ratio** option is selected, this value will act as the max width of the resized image.

**Height of resized image**

The height of the resized image. If **maintain aspect ratio** option is selected, this value will act as the max height of the resized image.

**Maintain aspect ratio**

If set to yes, the aspect ratio of the original image will not be altered and width and height parameters are used as maximum values.
Example: original image is 400x200px; with width = 100px and height = 100px the resulting image will be 100x25px; with width = 300px and height = 100px, the resulting image will be 200x100px.

**Copy text**

If set to yes, the 'Alt' and 'Title' fields of the full article image will be copied in intro image fields.

**Suffix of resized image**

This will be the suffix applied to the resized image.
You can use the placeholders `{width}` and `{height}` to insert pixel size of the resulting image. If **maintain aspect ratio** option is selected, these values will be the real pixel values of the image, rather than the values you set in **width** and **height** fields.