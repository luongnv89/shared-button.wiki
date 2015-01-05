# Custom sharing button

1. Custom sharing content

`var config = {

		/**

		 * URL to share

		 * Default: window.location.href

		 */
		 url:window.location.href,

		/**

		 * Title to share

		 * Default: window.document.title

		 */

		 title:window.document.title,

		/**

		 * Description of the sharing like the message to share

		 * Default: window.document.title

		 */
		 desc:window.document.title,

		/**

		 * Config for twitter

		 */

		 twitter:{

		 	/**

		 	 * Default: config.url

		 	 */

		 	url:window.location.href,

		 	/**

		 	 * Default: config.title

		 	 */

		 	text:window.document.title,

		 	via:'',

		 	hashtags:'',

		 	related:''

		 },

		/**

		 * Config for facebook

		 */

		 facebook:{

		 	/**

		 	 * Default: config.url

		 	 */

		 	url:window.location.href,
		 	/**
		 	 * Default: config.title

		 	 */

		 	text:window.document.title

		 },

		 /**
		 
		  * Linkedin button
		  
		  * @type {Object}
		  
		  */
		  
		  linkedin:{
		  
		  /**
		  
		 	 * Default: config.url
		 	 
		 	 */
		 	 
		  	url:window.location.href,
		  	
		  	/**
		  	
		 	 * Default: config.title
		 	 
		 	 */
		 	 
		  	title:window.document.title,
		  	
		  	/**
		  	
		  	 * Default: config.desc
		  	 
		  	 */
		  	 
		  	summary:window.document.title,
		  	
		  	/**
		  	
		  	 * Default: window.location.href
		  	 
		  	 */
		  	 
		  	source:window.location.href
		  	
		  },
		  
		 /**
		 
		  * Google plus button
		  
		  * @type {Object}
		  
		  */
		  
		  googleplus:{
		  
		  	/**
		  	
		 	 * Default: config.url
		 	 
		 	 */
		 	 
		  	url:window.location.href
		  	
		  },
		  
		  /**
		  
		
		* Email button
		
		
		*/
		
		  email:{
		  
		  	/**
		  	
		 	 * Default: config.url
		 	 
		 	 */
		 	 
		  	url:window.location.href,
		  	
		  	/**
		  	
		 	 * Default: config.title
		 	 
		 	 */
		 	 
		  	subject:window.document.title,
		  	
		  	/**
		  	
		  	 * Default: config.desc
		  	 
		  	 */
		  	 
		  	body:window.document.title,
		  	
		  	receiver:''
		  	
		  }
		  
	};`
	
Create share button with the config:

`sharebutton.createShareButton(config);`

   
For examples:   
`var config={   

     url:"http://luongnv.info/this-is-custom-url",   
           title:"This is custom title",   
           twitter:{   
              via:'luongnv89',   
              hashtags:'sharebutton'   
           },   
           email:{   
             receiver:'luongnv89@gmail.com'   
           }   
};   
sharebutton.createShareButton(config);   
`   
You can customize the configuration of share button anytime in the application as you want by reconfig and re-create share button.   

