To enable, set the `Enable LinkedIn` option to true .
WikiPublisher can be integrated with LinkedIn to post discussions for any page from your company account.
The discussions on LinkedIn are shown on the related page of your Wiki.
To set up your LinkedIn integration:
1. Create a developer app from https://www.linkedin.com/developers/apps .
2. Connect and verify the company page you wish to create Discussions for.
3. Go to the Products menu, and add all 3 products. You may need special permission from LinkedIn for some of them.
4. Go to the Auth menu, and add a redirect url with the complete link to your `Special:LinkedinDiscussions` page.
Example: `https://example.com/index.php/Special:LinkedinDiscussions`.
5. Copy the client ID, and client secret, and add it to your `LocalSettings.php` file.
** a. Client ID as the `LinkedIn_CLIENT_ID` setting
** b. Client Secret as the `LinkedIn_CLIENT_SECRET` setting
6. Go to the `Special:LinkedInDiscussion` page, and click on Authenticate LinkedIn . You should be logged in succesfully after that. The page will now
list all of your site's pages, with a new option, to Create Discussion for them.
