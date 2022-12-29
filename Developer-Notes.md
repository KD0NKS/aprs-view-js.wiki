# Building 
You must use yarn to build the project.  Using npm will result in conflicting dependencies involving eslint and typescript.

## Building for distribution
https://nklayman.github.io/vue-cli-plugin-electron-builder/guide/recipes.html#multiple-pages

## Images
Images in src/assets/* should be kept in sync with src/services/APRSSymbolService.ts.  The values in APRSSymbolService was set to data to improve performance.