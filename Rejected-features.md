Inevitably, some features are considered but rejected. This page documents the ideas we have already considered but decided to not implement.

## Different sized images for different social networks

The recommended image sizes for every social network may differ slightly. There are three reasons not to implement this feature.

Generating multiple sized images becomes really complicated and resource intensive really fast. You'd have to define social networks and templates to use on each one of them per menu item. The overrides between menu items, categories and articles would have to take these multiple templates into account. Your experience as a site builder or administrator would suffer. The performance would suffer, too. You'd use up too much disk space with the generated images. It's a messy solution.

If you enable caching on your page the plugin events required to generate the sharing image will not be called. Joomla will respond with a cached page. Since you cannot cache by user agent (only mobile vs desktop user agents) you can't serve a different image to each social network. Therefore it'd require you to turn off caching on your sites.

Most importantly, if you define a 1200x640 pixel image in an `og:image` meta tag most social network platforms and chat applications will be able to resize and crop the image to match their template. If you want to be extra sure use a 1200x800 pixel image and make sure that your important content will be in a 1000x600 area in the middle of the image.

Between a messy interface, bad performance, use of too much disk space, the necessity to disable caching (further hurting performance) and the fact that there is already a solution we felt that this feature made no sense to implement at all.