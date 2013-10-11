I encountered this problem when developing websites with potentially numerous static/dynamically generated links (eg. blogs-articles/project-pages, etc.).  What happens if ajaxified anchor links (or user-inputted browser urls) aren't explicitly found in the site.xml, but you still need to transition into those pages (or preload specific stuff) as if it's an Ajax-based page? This guide provides a workaround to get around such a limitation, allowing you to dynamically add (on-the-fly/on-demand) valid pages to specific branches in your Site Model structure at runtime in order to successfully transition into those pages!

The basic premise is to consider whether to dynamically add a page, given a navigation change that occurs (or when you first enter the website). (This "change" will happen as a deeplink, since the page isn't declared in the Site XML explicitly. The objective is to prevent this from happening by hooking the `onChange` event to consider whether dynamically add a page into the Site Model beforehand via `Gaiajax.api.setOnDemandPage()` method.  Also, your "landing page" must also be considered right after the Site Model is loaded and parsed, to be added into the Site Model. Thus, this is the basic code structure you use:

	Gaiajax.api.onSiteXMLReady.add( function() {
		var gaiaOnDemandHandler = function() {
                   // given current situation, consider whether to use Gaiajax.api.setOnDemandPage() and what parameters to use if so.
                }
		Gaiajax.api.onChange.add( gaiaOnDemandHandler) ;
		gaiaOnDemandHandler();
	});


Here's a basic rundown of the parameters for `setOnDemandPage()`:

`setOnDemandPage(src:String, branchPath:String, id:String, assetBranchPath:String, title:String)`

* `src` (Required) The "src" attribute of the page.
* `branchPath` (Optional) Where to place this page in the Site Model XML, either at root or some available branch path location.  (NOTE: Currently, I do not have the functionality to dynamically add branches on the fly....so, the branch location must be available in the site XML already. Dynamically adding branch paths is  a Roadmap feature.)
* `id` (Required) The "id" attribute of the page.
* `assetBranchPath` (Optional) A branch path pointing to a page node found in the Site XML, which contains asset nodes to use for the newly added page.
* `title` (Required)  The "title" attribute of the page.

wip. more detail and examples.