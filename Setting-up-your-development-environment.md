Joomla Bible Study is now using [Phing](http://www.phing.info/) for most operations involving building, testing, and packaging the extension. As a prerequisite for setting up a development environment as described below, Phing must be installed. See the Phing [installation instructions](http://www.phing.info/trac/wiki/Users/Installation) to set it up.
The first thing is to do is to [fork](https://help.github.com/articles/fork-a-repo) this repository, and then clone your own fork somewhere on your computer. It is not necessary to clone into your development web server's root directory, as phing will be used to create symbolic links to your web server.

### Configuring your environment
1. Open your *terminal* or windows *command prompt*.
2. Navigate to the directory where the repository was cloned.
3. Run `phing dev.setup`
You will be prompted to set some configuration variables:

`Enter the path to your Joomla! root directory [/Applications/MAMP/htdocs/] ?`
+ This is the path to your webserver's public root directory.

`Set Joomla folder name [joomla-dev] ?`
+ Enter the name of the folder where Joomla is installed, **OR** where you would like Joomla to be setup.

`Stage Joomla? [n] ?`
+ When staging, Joomla will be cloned from github into the folder name specified in the previous prompt.

**Note:** The version cloned is specified in the `build.xml` file.

Depending on whether Joomla needs to be stage, it may take a few minutes to setup the environment.

## Submitting pull requests
-- in the works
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