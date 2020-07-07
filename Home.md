## Software requirements

* [Web server](https://httpd.apache.org/download.cgi)
* [MySQL database](https://downloads.mariadb.org/)
* [PHP 7+](https://www.php.net/downloads.php) with intl, mysqli, and curl modules
* [Composer](https://getcomposer.org/download/)

https://en.wikipedia.org/wiki/User_talk:Cyberpower678/Archive_68#InternetArchiveBot_setup_and_requirements

## Wiki requirements

Install the extensions:

* [OAuth extension](https://www.mediawiki.org/wiki/Extension:OAuth)
* [Scribunto extension](https://www.mediawiki.org/wiki/Extension:Scribunto)

## InternetArchiveBot installation

Follow the installation instructions in the README:
https://github.com/internetarchive/internetarchivebot/tree/master#readme

See the install script for the Docker method:
https://github.com/PowerpediaInterns/mediawiki-docs-InternetArchiveBot/blob/master/Scripts/install-docker.sh

## Wiki setup

On the wiki, create an account for the bot, named "InternetArchiveBot" for example. The account must have the ["mwoauthproposeconsumer" OAuth right](https://www.mediawiki.org/wiki/Extension:OAuth#User_rights).

### OAuth setup

1. Login to the bot account on the wiki.
2. Go to the "Special:OAuthConsumerRegistration/propose" page.
3. Propose an OAuth owner-only consumer:
    * **Application name:** InternetArchiveBot owner
    * **Application description:** InternetArchiveBot owner
    * Enable "This consumer is for use only by InternetArchiveBot."
    * Enable the "By submitting this application..." acknowledgment.
    ![OAuth owner-only consumer](https://github.com/PowerpediaInterns/mediawiki-docs-InternetArchiveBot/raw/master/Images/Screenshots/OAuth%20owner-only%20consumer.png)
4. Save the 4 tokens: consumer token, consumer secret, access token, and access secret.
5. Go to the "IABot Management Interface". Right click on the login link, and copy it. It should contain the OAuth callback URL.
6. Go to the "Special:OAuthConsumerRegistration/propose" page.
7. Propose an OAuth editor consumer:
    * **Application name:** InternetArchiveBot editor
    * **Application description:** InternetArchiveBot editor
    * **OAuth "callback" URL:** http://192.168.56.56:8080/oauthcallback.php?action=login&wiki=demo&returnto=http://192.168.56.56:8080/
    * Enable "Allow consumer to specify a callback in requests and use "callback" URL above as a required prefix.".
    * Enable applicable grants:
        * High-volume editing
        * Edit existing pages
        * Edit protected pages
        * Create, edit, and move pages
    * Enable the "By submitting this application..." acknowledgment.
    ![OAuth editor consumer](https://github.com/PowerpediaInterns/mediawiki-docs-InternetArchiveBot/raw/master/Images/Screenshots/OAuth%20editor%20consumer.png)
8. Save the 4 tokens: consumer token, consumer secret, access token, and access secret.
9. From an account with the ["mwoauthmanageconsumer" OAuth right](https://www.mediawiki.org/wiki/Extension:OAuth#User_rights), go to the "Special:OAuthManageConsumers/proposed" page.
10. Approve the two proposed OAuth consumers.

### Import templates

You may need certain templates, such as the Webarchive template. You can use the ["Special:Export" page on Wikipedia](https://en.wikipedia.org/wiki/Special:Export) and "Special:Import" page on the wiki to export and import pages.

```
Template:Webarchive
Module:Webarchive
Module:Webarchive/data

Template:Deadlink
Template:Dead link
Template:Reflist
Template:Cite web
Module:Citation/CS1
Module:Citation/CS1/Configuration
Module:Citation/CS1/Whitelist
Module:Citation/CS1/Utilities
Module:Citation/CS1/Date_validation
Module:Citation/CS1/Identifiers
Module:Citation/CS1/COinS
Module:Citation/CS1/styles.css
Module:Check for unknown parameters
Module:Unsubst
Module:Namespace detect
Module:Namespace detect/config
Module:Namespace detect/data
Template:Fix
Template:Fix/category
```

https://en.wikipedia.org/wiki/User_talk:Cyberpower678/Archive_69#InternetArchiveBot_setup_and_requirements

## InternetArchiveBot config file setup

1. Open the file "internetarchivebot/app/src/deadlink.config.local.inc.php"
2. Under `$oauthKeys`, fill the OAuth owner-only consumer tokens under the `bot` key, and fill the OAuth editor consumer tokens under the `webappfull` key. Tokens under the `webappbasic` key can be blank.
3. For database access, an associative array can be set:
```
$wikiDBs = [
    'default' => [
        'host' => '192.168.56.56',
        'port' => '3306',
        'user' => 'wiki_app_user',
        'pass' => 'password',
        'db' => 'wiki_demo',
        'revisiontable' => 'revision',
        'texttable' => 'text',
        'pagetable' => 'page'
    ]
];
```
4. Set the username:
```
$interfaceMaster['members'][] = "InternetArchiveBot";
```

## InternetArchiveBot web interface setup

1. Login to the "IABot Management Interface".
2. It should redirect to the wiki, either to a wiki login page if not logged in yet or to a "Special:OAuth/authorize" page. Login to the InternetArchiveBot account on the wiki, and allow the OAuth application.
3. Configure system globals:

    ![InternetArchiveBot - Configure system globals](https://github.com/PowerpediaInterns/mediawiki-docs-InternetArchiveBot/raw/master/Images/Screenshots/InternetArchiveBot%20-%20Configure%20system%20globals.png)
4. Define wiki:
    * **i18n source URL:** https://192.168.56.56/demo/api.php
    * **i18n source name:** meta
    * **Default language:** en
    * **The root URL of the wiki:** https://192.168.56.56/demo
    * **URL to wiki API:** https://192.168.56.56/demo/api.php
    * **URL to wiki OAuth:** https://192.168.56.56/demo/index.php?title=Special:OAuth
    * **Enable runpage for this wiki:** Yes
    * **Enable nobots compliance:** Yes
    * **OAuth key set to use:** default
    * **Wiki DB to use:** default

    ![InternetArchiveBot - Define wiki](https://github.com/PowerpediaInterns/mediawiki-docs-InternetArchiveBot/raw/master/Images/Screenshots/InternetArchiveBot%20-%20Define%20wiki.png)
5. Define user groups:
    * root:

        ![InternetArchiveBot - Define user groups - root](https://github.com/PowerpediaInterns/mediawiki-docs-InternetArchiveBot/raw/master/Images/Screenshots/InternetArchiveBot%20-%20Define%20user%20groups%20-%20root.png)
    * bot:

        ![InternetArchiveBot - Define user groups - bot](https://github.com/PowerpediaInterns/mediawiki-docs-InternetArchiveBot/raw/master/Images/Screenshots/InternetArchiveBot%20-%20Define%20user%20groups%20-%20bot.png)
    * admin:

        ![InternetArchiveBot - Define user groups - admin](https://github.com/PowerpediaInterns/mediawiki-docs-InternetArchiveBot/raw/master/Images/Screenshots/InternetArchiveBot%20-%20Define%20user%20groups%20-%20admin.png)
    * user:

        ![InternetArchiveBot - Define user groups - user](https://github.com/PowerpediaInterns/mediawiki-docs-InternetArchiveBot/raw/master/Images/Screenshots/InternetArchiveBot%20-%20Define%20user%20groups%20-%20user.png)
    * basicuser:

        ![InternetArchiveBot - Define user groups - basicuser](https://github.com/PowerpediaInterns/mediawiki-docs-InternetArchiveBot/raw/master/Images/Screenshots/InternetArchiveBot%20-%20Define%20user%20groups%20-%20basicuser.png)

    See this comment for more explanations:
    https://github.com/cyberpower678/Cyberbot_II/issues/61#issuecomment-641425708
6. Configure bot behavior:

    ![InternetArchiveBot - Configure bot behavior](https://github.com/PowerpediaInterns/mediawiki-docs-InternetArchiveBot/raw/master/Images/Screenshots/InternetArchiveBot%20-%20Configure%20bot%20behavior.png)

    See documentation on settings: https://meta.wikimedia.org/wiki/InternetArchiveBot#Configuration
7. Define archive templates:
    * **Template name:** webarchive
    * **Template behavior:** Append template to URL
    * **This is the name of the template being edited.:** `{{webarchive|url=[|1=]{archiveurl}|date=[|2=]{archivetimestamp:automatic}|title={title}}}`