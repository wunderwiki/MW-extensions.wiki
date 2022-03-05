# Installation
1. Unpack this extension into your Mediawiki site's `Extensions` directory. It is essential that the name of the directory remain WikiPublisher .
2. Add the snippet below at the end of your `localSettings.php` file, located in your site's root. Replace the Site Address and Site Name values with your own.

`$wgWikiPublisherConfig = [`

`"Site Address" => "https://yoursiteaddress.com/",`

`"Site Name" => "Your Site's Name",`

`];`

3. Add the line wfLoadExtension( 'WikiPublisher' ); after the above snippet.
WikiPublisher is installed!
# WikiPublisher settings
All settings are saved in the `LocalSettings.php` file located in the root of your site, in the following format:

`$wgWikiPublisherConfig = [`

`"SETTING" => "VALUE",`

`];`

The full list of available settings is available on the `Special:WikiPublisherSettings` page of your site.
