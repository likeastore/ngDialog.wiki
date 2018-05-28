# Loading Templates with $templateCache

If you want to use the **[Pro Tip](https://www.npmjs.com/package/ng-dialog#pro-tip-about-templates)** to load your templates with template cache you can simply do the following : 

`angular.module('ngDialog').run(['$templateCache', function ($templateCache) {
    $templateCache.put('default',
        "<div>\n" +
        "Test" +
        "</div>\n" +
        "");
}]);`

If you load the $templateCache with the same ngDialog module then you don't have to load another module as dependency. 