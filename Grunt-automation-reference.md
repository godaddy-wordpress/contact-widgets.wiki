The following grunt commands are available to automated many repetitive tasks.

Note: It is recommended to run grunt inside VVV if possible as to make sure all system package are installed.

1. `grunt` - Will minify css files and uglify js files
1. `grunt pot` - Will regenerate the .pot file and all .po files
1. `grunt po2mo` - Will update all .mo files
1. `grunt update_translation` - Will run `grunt pot` and then `grunt po2mo` right after
1. `grunt build` - Will build the package for release on .org
1. `grunt deploy` - Will deploy the package on .org after building it

`npm version MINOR|MAJOR|PATH` is used to increment the version of the plugin