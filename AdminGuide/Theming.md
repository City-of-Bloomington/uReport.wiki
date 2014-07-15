# Theming
Starting in version 1.10 you can now override template and block files with your
own, customized versions.  This makes it easier to custom style the application,
while preserving you customizations as you perform upgrades over time.

Basically, uReport will look for custom version of Blocks and Templates inside your
SITE_HOME.  It will use the SITE_HOME version instead of the APPLICATION_HOME
version.  So all you need to do, inside SITE_HOME, is recreate the directory structure
to any file you wish to customize.

Some popular files to customize are:
* templates/html/partials/banner.inc
* templates/html/partials/footer.inc
* blocks/html/loginForm.inc

But really, you can override any blocks and/or templates this way.

## CSS
I still don't have a good way of providing your own custom CSS in the SITE_HOME.
The problem is SITE_HOME is not web accessible.  However, since you can provide your
own custom header template, you can certainly just put custom styles into the
header HTML itself, without using a seperate file.  That's just a workaround idea,
for now.
