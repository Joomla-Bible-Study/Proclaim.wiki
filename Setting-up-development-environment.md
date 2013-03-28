Joomla Bible Study is now using [Phing](http://www.phing.info/) for most operations involving building, testing, and packaging the extension. As a prerequisite for setting up a development environment as described below, Phing must be installed. See the Phing [installation instructions](http://www.phing.info/trac/wiki/Users/Installation) to set it up.

## Getting the latest version
--in the works

## Linking to Joomla

## Building the component

## Submitting pull requests

## Packaging components
The Joomla Bible Study extension is composed of components, modules, plugins, and third party addons. Each of these parts can be packaged to be installed in Joomla individually or as a whole using the specific phing targets outlined below.

`phing package`
+ creates **/build/packages/pkg_biblestudy.zip** consisting of component, modules and plugins

`phing package.component`
+ creates **/build/packages/components/com_biblestudy.zip**

`phing package.modules`
+ creates **/build/packages/modules/mod_biblestudy.zip**
+ creates **/build/packages/modules/mod_biblestudy_podcast.zip**

`phing package.plugins`
+ creates **/build/packages/plugins/plg_biblestudy_finder.zip**
+ creates **/build/packages/plugins/plg_biblestudy_search.zip**
+ creates **/build/packages/plugins/plg_biblestudy_podcast.zip**
+ creates **/build/packages/plugins/plg_biblestudy_backup.zip**

`phing package.addons`
+ creates **/build/packages/addons/plg_xmap_jbs.zip**
+ creates **/build/packages/addons/com_jbsmigration.zip**
+ creates **/build/packages/addons/joomsef_com_biblestudy.zip**