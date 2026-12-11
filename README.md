# Advanced Query Builder widget
This is an advanced query builder allowing to build much more complex queries compared to the OOTB filter widget.
Supports complex conditions, deep nesting, AND/OR conditions and more.

It is based on the [jQuery QueryBuilder](https://querybuilder.js.org/) library.

## Usage
Similar to the filter widget, it expects a infotable with the datashape definiton. This can vary at runtime. 
The widget then generates a query expression.

## Building and publishing

The following commands allow you to build and compile your widget:

* `npm run build`: builds the extension. Creates a new extension zip file under the `zip` folder.
* `npm run watch`: watches the source files, and whenever they change, do a build
* `npm run upload`: creates a build, and uploads the extension zip to the thingworx server configured in `package.json`.

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
This component is distributed under the ISC License. See [LICENSE.MD](LICENSE.MD) for the full license terms, original copyright holder, and permission notice.
<!-- VELOTIC-LEGAL-END -->
