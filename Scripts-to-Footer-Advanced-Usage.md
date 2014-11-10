Scripts-To-Footer strives to be developer-friendly, allowing you the ability to customize the behavior. For instance, the plugin has a few filters that can be employed to manually set the behavior of the plugin. Below are a few examples.

### Custom Post Type Support

The `scripts_to_footer_post_types` filter can be used to change the post types the plugin is applied to (it applies to pages and posts by default). 

For example, if you have a custom post type called "project" you could add support for the Scripts-to-Footer metabox via the post type filter like this:

```php
function stf_add_cpt_support( $post_types ) {
	$post_types[] = 'project';
	
	return $post_types;
}
add_filter( 'scripts_to_footer_post_types', 'stf_add_cpt_support' );
```

Or, if you wanted to remove support for the `post` type you can use this code:

```php
function stf_remove_post_type( $post_types ) {
	if( is_array( $post_types ) && isset( $post_types['post'] ) )
		unset( $post_types['post'] );
	
	return $post_types;
}
add_filter( 'scripts_to_footer_post_types', 'stf_remove_post_type' );
```

### Excluding Pages/Posts Via Filter
As of version 0.5 you can either use the checkbox option to disable the plugin's action on a specific page/post, or you can utilize a filter. The filter also passes the post/page id, which might be useful for more advanced development. For example:

```php
function stf_exclude_my_page( $exclude_page, $post_id ) {
	if( is_front_page() ) {
		$exclude_page = 'on'; // this turns on the "exclude" option
	}
	return $exclude_page;
}
add_filter( 'scripts_to_footer_exclude_page', 'stf_exclude_my_page' );
```

### Place a script in the header (aka "exlcude" from Scripts-to-Footer)

Some scripts really want to be placed in the header, because they need to occur on the page load prior to another piece of code in the body (for example, many slider plugins or "lightbox" style effects may require jquery to load in the header). It's important to realize that by doing the below fix, any other plugins you activate that require jQuery to load their scripts might not function until you manually add them to the list, because this tells WordPress that jQuery (in this example) is not loaded, so all scripts dependent upon it will not load.

Also, WordPress comes [packed with a bunch of the latest stable version of scripts](http://codex.wordpress.org/Function_Reference/wp_register_script#Handles_and_Their_Script_Paths_Registered_by_WordPress), and you should utilize them!

If you run into issues with a specific script, be sure that it (and any scripts it is dependent upon, like jQuery, or are dependent upon it) are placed in the header when the plugin is running by placing this code in your `functions.php` file or a custom plugin:

```php
add_action( 'wp_print_styles', 'stf_deregister_scripts', 100 );
add_action( 'wp_head', 'stf_head_scripts' );

// This function removes the scripts from the WordPress built-in 
function stf_deregister_scripts() {
	wp_deregister_script( 'jquery' ); // The slug or name used to enqueue the script
}

// This function places the actual script output html directly into the header
function stf_head_scripts() { // The html for the script that will be placed in the header
	// the correct url to the WordPress includes folder and file
	// See codex: http://codex.wordpress.org/Function_Reference/includes_url
	$url = includes_url( 'js/jquery/jquery.js' ); 

	// Echo the script 
	echo '<script type="text/javascript" src="' . $url . '"></script>';

}
```

Be sure to remove the `add_action`s or delete this code if you stop using the plugin.