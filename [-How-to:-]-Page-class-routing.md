If you're using something like a single compiled monolithic JS file to store all your application/page-related functionality, and do not wish to preload individual page-specific JS files, you can still use Kilogaiajax and initialize your pages accordingly. Here's a possible way to go about it.

Example app structure, a single initialized application instance yet to be started:

	var myApp = new (function() {
		this.main = function() {  // main starting execution code begins here
			
			
		}
		
		// declare page initialization methods here
		this.BaseDefaultPage = function() {
			
		}
		this.HomePage = function() {
			
		}
		this.AboutPage = function() {
			
		}
		
	})();


Using "onSiteXMLReady" as an event hook to intiialize your application is optional. In this case, I wanted the Site Model to be ready before doing anything. 

I've listed several METHODS you can choose from. It's up to you to decide how you want to remotely initialize your pages before transiting them in.

METHOD 1 - direct execution of page class method initialization code before transitioning it in

	Gaiajax.api.onSiteXMLReady( function() {
		
		myApp.main();

		Gaiajax.api.onBeforeTransitionIn.add( function() { 
			var appClassName = Gaiajax.api.getCurrentPage().json["@attributes"].className;
			if (myApp[appClassName]) {
				myApp[appClassName]();
			}
			else {
				myApp.BaseDefaultPage();
			}
		});	
		
	});


METHOD 2 - direct setting of "gaiaReady" to page class method

	Gaiajax.api.onSiteXMLReady( function() {
		
		myApp.main();
		
		Gaiajax.api.onBeforeReady.add( function() {
			var appClassName = Gaiajax.api.getTargetPage().json["@attributes"].className;
			gaiaReady = myApp[appClassName] || myApp.BaseDefaultPage;  // setup temporary 'gaiaReady' in global scope
		});
		
	});