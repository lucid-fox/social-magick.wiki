# Managing Template Options
_This page is in progress._

## Quick-start Templates

Social Magick comes with three quick-start templates pre-installed: Solid, Overlay, and Cutout. These are to help you get an idea of what you can do with the different options.

Here is how the templates start, and the generated images (using Joomla's pre-installed sample data):

| Template | Generated Image |
|----------|----------|
|<img src="https://github.com/lucid-fox/social-magick/blob/main/_assets/solid.png" alt="Solid Template" width="500px">|<img src="https://github.com/lucid-fox/social-magick/blob/main/_assets/solid-sample.png" alt="Solid Sample Generated Image" width="500px">|
|<img src="https://github.com/lucid-fox/social-magick/blob/main/_assets/overlay.png" alt="Overlay Template" width="500px">|<img src="https://github.com/lucid-fox/social-magick/blob/main/_assets/overlay-sample.png" alt="Overlay Sample Generated Image" width="500px">|
|<img src="https://github.com/lucid-fox/social-magick/blob/main/_assets/cutout.png" alt="Cutout Template" width="500px">|<img src="https://github.com/lucid-fox/social-magick/blob/main/_assets/cutout-sample.png" alt="Cutout Sample Generated Image" width="500px">|

## Managing Template Options

For the purposes of this documentation, we are going to use the Cutout template as an example.

Here are the options that are pre-installed with the plugin:
![Cutout template options 1](https://github.com/lucid-fox/social-magick/blob/main/_assets/magick-options-1.png)
![Cutout template options 2](https://github.com/lucid-fox/social-magick/blob/main/_assets/magick-options-2.png)

Let's go through them one-by-one.

### Template Name

This is going to be how you know which template to select in the menu, article, or category options. It should be short but memorable so that you can identify which template is which. For example, you can use properties of the template (like we did in the samples), or name them by where they should be used (like "default", "blog", or "events").

### Template Image

The basis of your template. If you are currently making open graph images for your site currently, you can save a blank version as a png and use that as your template. If you're not sure where to start, you can also remove the template image and select just a [background colour](#base-background-colour) instead.

### Template Width

The number of pixels wide your final Open Graph image should be. If it doesn't match your template image, your image will be resized and/or cropped to fit.

### Template Height

The number of pixels tall your final Open Graph image should be. If it doesn't match your template image, your image will be resized and/or cropped to fit.

### Base Background Colour

If you don't have a template image loaded, you can define a background colour for your open graph image instead.

### Background Colour Opacity

This is useful if you want to use an article image behind your template. Move the slider to the left to make the background colour more transparent. Move it to the right to make it more opaque. The default is all the way to the right, or 100% opaque.

### Font for text

The typeface your open graph images should use. Social Magick looks for fonts in the folder `plugins/system/socialmagick/fonts`; upload your desired font there, and it will be available for selection here. By default, Social Magick includes Open Sans (in both Bold and Bold Italic).

### Font size (in points)

Your desired font size, in points. If you mostly have short page titles, you can use a bigger font size. If you have very long page titles, stay around the default (32). If you define the font as too small, remember that people might not be able to read it when it's used in link previews, as it displays the image as much smaller.

### Text color

The color you want the generated text to be.

### Maximum Text Height (px) & Maximum Text Width (px)

These values define the bounding box for the text. (What is the maximum amount of space that the text can occupy if someone puts really long text in there?) It is easier to find these if you used some kind of design program (like Adobe Illustrator or Affinity Designer) to create your template. Then you can place a text box on the design where you want it, and check the dimensions like so:

![Text bounding box example](https://github.com/lucid-fox/social-magick/blob/main/_assets/textbox-size.png)

### Text Align

Where should the text align with respect to the bounding box (above)? Like any text editor, the options are left, middle, and right.

###  Centre text vertically?

Should the text be vertically aligned in the center? The default is yes; by selecting "No", the text will align to the top of the text box.

Let's see what happens if we select "No" in the cutout template:

![Vertical alignment to top example](https://github.com/lucid-fox/social-magick/blob/main/_assets/vertical-align-top.png)

Well, that doesn't look quite right, but it is definitely aligned to the top. We will fix the spacing in the next option:

### Adjust Position Vertically from **Top** (px)

How many pixels away from the top should the text be? Again, this is easier to figure out in an image program:
![Screenshot showing textbox position in Affinity Designer](https://github.com/lucid-fox/social-magick/blob/main/_assets/y-position-from-top.png)

In Affinity Designer, the bigger top left square means that it is showing the X and Y coordinates from the top left corner. Since we want the pixels away from the top, we will use the Y coordinate, and round it up to 93.

That gives us this:
![Vertical text positioning adjusted downward from the top](https://github.com/lucid-fox/social-magick/blob/main/_assets/vertical-positioning-top.png)

Much better!

### Adjust Position Vertically from **Centre** (px)

If we have set ["centre text vertically"](#centre-text-vertically) to "Yes", this text box replaces the above. This defines how many pixels from the centre of the template you want the **centre** of the textbox to be. This is a little confusing, so let's see another screenshot with the text centered vertically (and adjusted by 0, for now):


It looks okay, but if you look closely, you can see it's not quite lined up to the center of the circle. If we go back to our design file, we see why:


The center of the text box is above the center of the template, just by a bit.

