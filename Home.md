
# contao-bundle

This is meant to be used for the scaffolding of new custom contao plugins. You should be familiar with custom contao-bundles in general at least.

When you choose your target directory you also define the name and namespace of the plugin. So choose wisely!

After you cloned the repo to your target folder you have to call the `inialize.php` script. This will extract the vendor's and the bundle's name from the directory structure by using the last to steps. With these it will build a simple contao-bundle including a bundle file, an extension file, a contao-manager plugin file, a routes.yml and a services.yml file and a frontend controller to provide a minimal frontend route. As a last step the script deletes itself. You're on your own now!

All files are set to use the correct namespaces corresponding to your directory structure.

You'll have to install the plugin to your contao instance by requiring it with composer. This can be done by including the path to the plugin or exporting it to packagist but this goes beyond the scope of this wiki.

Install your bundle and check the frontend route. Then fit it to your needs.

**Happy coding!**



