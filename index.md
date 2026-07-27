<html>
<script type='text/javascript'>
	function initEmbeddedMessaging() {
		try {
			embeddedservice_bootstrap.settings.language = 'en_US'; // For example, enter 'en' or 'en-US'

			embeddedservice_bootstrap.init(
				'00Dg800000CkKrF',
				'Help_Agent_1_C',
				'https://trailsignup-3157c946a9fd2f.my.site.com/ESWHelpAgent1C1785177670129',
				{
					scrt2URL: 'https://trailsignup-3157c946a9fd2f.my.salesforce-scrt.com'
				}
			);
		} catch (err) {
			console.error('Error loading Embedded Messaging: ', err);
		}
	};
</script>
<script type='text/javascript' src='https://trailsignup-3157c946a9fd2f.my.site.com/ESWHelpAgent1C1785177670129/assets/js/bootstrap.min.js' onload='initEmbeddedMessaging()'></script>
</html>
