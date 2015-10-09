*/
/*--------------------------------------------------------------
>>> TABLE OF CONTENTS - FUNCTIONS.PHP:
----------------------------------------------------------------

# areavoices_setup()
	## load_theme_textdomain()
  ## add_theme_support( 'automatic-feed-links' );
  ## add_theme_support( 'title-tag' );
  ## add_theme_support( 'post-thumbnails' );
  ## add_image_size( 'featured-image', 750, 330, true );
  ## add_theme_support( 'html5' )
  ## add_theme_support( 'post-formats' )
  ## add_theme_support( 'custom-background' ) //Default color and image.
# areavoices_content_width()    //Set the content width in pixels.
# areavoices_widgets_init()     //Register widget area.
# function areavoices_scripts() //Enqueue scripts and styles.
  ## enqueue_style:	'style.css'
  ## enqueue_style: '/css/avicons.css'
  ## enqueue_style: '/css/style-1-default.css'
	## enqueue_script:'jquery'
  ## enqueue_script	'/js/navigation.js'
  ## enqueue_script	'/js/skip-link-focus-fix.js'
# add_theme_support( 'custom-header', $args );  //Implement the Custom Header feature.
# Requires
  ## '/inc/template-tags.php' //Custom template tags for this theme.
	## '/inc/extras.php' //Custom functions that act independently of the theme templates.
	## '/inc/customizer.php' // Customizer additions.
	## '/inc/jetpack.php' // Load Jetpack compatibility file.
# Customize the "Read More" link.*
# WP Customize Control*
# Custom Functions
	## Get Image Function (gdlr)*
	## Get Pagination Function (gdlr)*
	## Comment List Callback Function (gdlr)*
	## Jetpack: Remove default 'Share' filtering*

--------------------------------------------------------------*/