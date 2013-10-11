If your targeted online server environment cannot run PHP, or you wish to optimize the JSON output of the site XML by loading it from a cache (or saved file), you can simply run the `scripts/site.php` file on your localhost first, save the JSON output in a seperate file location (eg. `json/site.json`) and upload it. 

In your head tag, (not necessarily) right after importing the framework....

        <script src="js/site.js"></script>
	<script type="text/javascript">
             gaiaSiteJson = "json/site.json"
	</script>

Yup, that' simple.  Declare where the json file is located.