Plugins are like "mini-apps" within MyTCG-f3 - they are self-contained and modular, which makes it possible to easily re-use and share code. A plugin can consists of the following components:

* **mytcg.json** *(required)* _`/app/plugins/*author*/*plugin*/mytcg.json`_
  * The plugin configuration file. This file tells MyTCG-f3 everything that it needs to know in order to install, update, and remove plugins in a uniform way. This is the only component that a plugin is required to have.
* **controllers** _`/app/plugins/*author*/*plugin*/app/controllers/`_
* **models** _`/app/plugins/*author*/*plugin*/app/models/`_
* **views** _`/app/plugins/*author*/*plugin*/app/views/`_
* **assets** _`/app/plugins/*author*/*plugin*/assets/`_
* **storage** _`/app/plugins/*author*/*plugin*/storage/`_

You might notice that these components are organized in exactly the same way as the MyTCG-f3 script itself! Each plugin has its own "app" directory where application logic can be stored, as well as an **assets** directory (for static CSS and JS) and a **storage** directory (where you could keep logs, or files for a Jig database).

This is the *recommended* schema. The only files the are actually **required** to be stored in this way are the controllers and mytcg.json, but for consistency it's recommended to keep your plugin files organized as described.

## Publishing & Updates
It's important to note that if you'd like to **share** your plugins with others via the plugin registry (this is the list of available plugins that is displayed in the MyTCG-f3 admin interface), your plugin **must be hosted on GitHub**.

## Prioritization
The MyTCG-f3 router looks for files in this order:

1. Local files
2. Plugin files
3. Core files

This means that plugin routes will take precedence over core routes of the same name, but routes defined in the local namespace will take precedence over *everything*. 

## mytcg.json
This is the most basic example of a valid `mytcg.json` file, containing only the bare minimum required fields:

```json
{
	"name": "Guess the Card",
	"author": "Filler00",
	"version": "1.0",
	"description": "A simple guess the card game."
}
```

MyTCG-f3 will use this version number to determine when an update is available for a plugin, so this should be changed whenever a new stable release is available.

### Options
The following `mytcg.json` fields are optional.

##### authorUrl
A link to the author's homepage.
```json
"authorUrl": "https://filler00.com"
```

##### supportUrl
A link where users can seek information/support/documentation for the plugin. If left blank, a link to the GitHub repository is provided.
```json
"supportUrl": "https://filler00.com/project/mytcg-f3"
```

##### enableAdminNav
Activates a link for the plugin in the admin panel sidebar navigation. Defaults to `false` if not provided.
```json
"enableAdminNav": true
```

##### faIcon
If `enableAdminNav` is true, a Font Awesome icon can be provided for use in the sidebar navigation.
```json
"faIcon": "fa-puzzle-piece"
```

##### initFiles
A list of plugin files to be moved to another location after installation. You should generally avoid using this and aim to keep all plugin related files in the plugin's own directory, since this process isn't reverted during uninstallation and can result in a bunch of orphaned files everywhere if not kept in check. 

However, in some cases it's convenient where the user would otherwise need to move a file themselves (ie. for games, which need to be in the `app/controllers/local/games` directory to activate.
```json
"initFiles": [
	{
		"source": "GuessTheCard.php.tmp",
		"destination": "app/controllers/local/games/GuessTheCard.php"
	}
]
```

##### database
If your plugin requires its own tables in the database, you should define the table schema in the **database** field. When a plugin is added, updated, or deleted, MyTCG-f3 automatically provisions the database accordingly.

The `name`, `fields`, and `primary-key` fields are required.

You should be mindful of **other tables and plugins** and namespace your tables so that they wont conflict with other components.

You might also consider using a Jig database instead if your data is fairly simple, since this can be stored within the plugin's own directory and wouldn't conflict with other components.
```json
"database": [
	{
		"name": "filler00_news",
		"fields": [
			{"name": "id", "options": "INT NOT NULL AUTO_INCREMENT"},
			{"name": "subject", "options": "VARCHAR(255)"},
			{"name": "author_id", "options": "INT NOT NULL"},
			{"name": "date", "options": "DATE"},
			{"name": "content", "options": "TEXT"}
		],
		"primary-key": "id",
		"indexes": ["author_id"],
		"foreign-keys": [
			{"name": "author_id", "reference": "members(id)"}
		]
	},
	{
		"name": "filler00_news_comments",
		"fields": [
			{"name": "id", "options": "INT NOT NULL AUTO_INCREMENT"},
			{"name": "post_id", "options": "INT NOT NULL"},
			{"name": "author_id", "options": "INT NOT NULL"},
			{"name": "date", "options": "DATE"},
			{"name": "content", "options": "TEXT"}
		],
		"primary-key": "id",
		"indexes": ["author_id"],
		"foreign-keys": [
			{"name": "post_id", "reference": "filler00_news(id)"},
			{"name": "author_id", "reference": "members(id)"}
		]
	}
]
```