I encountered this problem when developing websites with potentially numerous static/dynamically generated links (eg. blogs-articles/project-pages, etc.).  What happens if ajaxified anchor links (or user-inputted browser urls) aren't explicitly found in the site.xml, but you still need to transition into those pages (or preload specific stuff) as if it's an Ajax-based page? This guide provides a workaround to get around such a limitation, allowing you to dynamically add (on-the-fly/on-demand) valid pages to specific branches in your Site Model structure at runtime in order to successfully transition into those pages!

The basic premise is to consider whether to dynamically add a page, given a navigation change that occurs (or when you first enter the website). (This "change" will happen as a deeplink, since the page isn't declared in the Site XML explicitly. The objective is to prevent this from happening by hooking the `onChange` event to consider whether dynamically add a page into the Site Model beforehand via `Gaiajax.api.setOnDemandPage()` method.  Also, your "landing page" must also be considered right after the Site Model is loaded and parsed, to consider whether it needs to be considered a valid page to be added. Thus, this is the basic code structure you use:

	Gaiajax.api.onSiteXMLReady.add( function() {
		var gaiaOnDemandHandler = function() {
                   // given current situation, consider whether to use Gaiajax.api.setOnDemandPage()
                }
		Gaiajax.api.onChange.add( gaiaOnDemandHandler) ;
		gaiaOnDemandHandler();
	});



wip.