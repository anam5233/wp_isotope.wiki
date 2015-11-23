Welcome to the wp_isotope wiki!

I use this [Attachment](https://wordpress.org/plugins/attachments/) plugin for doing this. 

At first you have to install it in wordpress. Then add this two line in your page template which you want to show as your portfolio page 

`add_filter( 'attachments_setting_screen', '__return_false');`

`add_filter( 'attachments_default_instance', '__return_false' );`

I want to get the picture tags . So I use this array for this. 

    array(
	'name'	=> 'title', 
	'type'	=> 'text', 
	'label'	=> __('Title', 'attachments'),
	'default'	=> 'title'
    ),

    array(
	'name'	=> 'tags', 
	'type'	=> 'text', 
	'label'	=> __('Tags', 'attachments'),
    ),