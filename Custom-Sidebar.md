# Adding images to the sidebar
MediaWiki's sidebar page is MediaWiki:Sidebar . You can add or remove links from the sidebar menu from there.
WikiPublisher adds a special feature that MediaWiki doesn't support. Instead of just text, you can even add images to the sidebar, by using the syntax
{{{IMAGE=Your Image File.png}}} .
For example: AIoT_User_Group|{{{IMAGE=AIoT Framework.png}}} will add the AIoT Framework.png image to the sidebar, clicking on it will link to the
AIoT_User_Group page.

# Creating a custom sidebar for selected pages
You can categorize pages into different categories, and customize the logo and sidebar for each category.
1. Add this snippet to any page source, replacing The Category with the one you want: `<s data-category="The Category"></s>`
2. Add the below snippet to your settings:

`"Categories" => [`

`"The Category" => [`

`"Logo" => "$wgResourceBasePath/resources/assets/TheCategoryLogo.png",`

`"LogoUrl" => "/index.php/TheCategoryMainPage",`

`"Sidebar" => "TheCategorySidebar",`

`]`

`],`

`Logo` is the path to the logo file. `LogoUrl` is the url clicking on the logo will lead to. If not set, this will keep the original logo's url.
`Sidebar` is the page for the customized sidebar. By default, this is `MediaWiki:Sidebar`. `$wgResourceBasePath` is the full path to your resources folder.

