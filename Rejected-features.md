Inevitably, some features are considered but rejected. This page documents the ideas we have already considered but decided to not implement.

## Different sized images for different social networks

The recommended image sizes for every social network may differ slightly. There are three reasons not to implement this feature.

Generating multiple sized images becomes really complicated and resource intensive really fast. You'd have to define social networks and templates to use on each one of them per menu item. The overrides between menu items, categories and articles would have to take these multiple templates into account. Your experience as a site builder or administrator would suffer. The performance would suffer, too. You'd use up too much disk space with the generated images. It's a messy solution.

If you enable caching on your page the plugin events required to generate the sharing image will not be called. Joomla will respond with a cached page. Since you cannot cache by user agent (only mobile vs desktop user agents) you can't serve a different image to each social network. Therefore it'd require you to turn off caching on your sites.

Most importantly, if you define a 1200x640 pixel image in an `og:image` meta tag most social network platforms and chat applications will be able to resize and crop the image to match their template. If you want to be extra sure use a 1200x800 pixel image and make sure that your important content will be in a 1000x600 area in the middle of the image.

Between a messy interface, bad performance, use of too much disk space, the necessity to disable caching (further hurting performance) and the fact that there is already a solution we felt that this feature made no sense to implement at all.

## Support for third party extensions, CCKs, page builders and so on

Our design goal was to provide Open Graph images for core Joomla content. We do not use third party CCKs, page builders etc. We use template overrides and Joomla core custom fields which turn Joomla into a very powerful CCK on its own right. Therefore we felt it is redundant supporting something that's not necessary and would overcomplicate the logic of the plugin.

Third party extensions which do not fall under the content category can already set the title of the page and we can use it. If you want to override this behaviour you can create template overrides and set the `socialMagickText` and / or `socialMagickImage` properties in the Joomla application object to set your custom text and image respectively. Therefore you already have support for every possible third party extension using core Joomla features.