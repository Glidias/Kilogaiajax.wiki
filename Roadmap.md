This page provides a list of primary missing features (that I forgot to have) in the framework that should be included in.

1. Provide support for custom default preloader transition methods with complete callbacks. eg. `Gaiajax.api.setDefaultPreloaderIn( function(callback) {} );` and `Gaiajax.api.setDefaultPreloaderOut( function(callback) {} );`. Currently, preloader animations transition out together with page contents transitioning in, but some users might want these transitions to always occur in succession, or in a manner in which the callback flow to transition in a page occurs slightly later.

2. Provide support to preload basic TextAsset (ie. .txt  "text/plain" ) files as well within the Site XML.

3. Improve `setOnDemandPage` API. Allow sub-branch locations to be dynamically created on the fly instead of  having to be declared the Site XML first.