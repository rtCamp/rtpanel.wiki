

## Actions



### rtp_head


Used to add style/scripts after wp_head hook before closing of head tag.


#### Example



    
    function custom_rtp_head() { ?>
    <p>This code is call after wp_head hook and before closing of head tag. </p><?php
    }
    add_action( 'rtp_head', 'custom_rtp_head' );




### rtp_hook_begin_body


Adds content at the beginning of the body tag.


#### Example



    
    function custom_rtp_hook_begin_body() { ?>
    <p>This is the beginning of body tag.</p><?php
    }
    add_action( 'rtp_hook_begin_body', 'custom_rtp_hook_begin_body' );



### rtp_hook_begin_main_wrapper


Adds content at the beginning of the #main-wrapper.


#### Example



    
    function custom_rtp_hook_begin_main_wrapper() { ?>
    <p>This is the beginning of #main-wrapper.</p><?php
    }
    add_action( 'rtp_hook_begin_main_wrapper', 'custom_rtp_hook_begin_main_wrapper' );




### rtp_hook_begin_header


Adds content at the beginning of the header (.rtp-header)


#### Example



    
    function custom_rtp_hook_begin_header() { ?>
    <p>This is the begin of .rtp-header</p><?php
    }
    add_action( 'rtp_hook_begin_header', 'custom_rtp_hook_begin_header' );



### rtp_hook_end_header


Adds content at the end of the .rtp-header div.


#### Example



    
    function custom_rtp_hook_end_header() { ?>
    <p>This is the end of .rtp-header</p><?php
    }
    add_action( 'rtp_hook_end_header', 'custom_rtp_hook_end_header' );




### rtp_hook_before_header


Used to add content before header ( #header ).


#### Example



### rtp_hook_after_header

Used to add content after header ( #header ).  By default rtPanel uses this hook to show the nav menu/page list.

#### Example
	    function custom_hook_after_header() { ?>
	    <p>This is after #header</p><?php
	    }
	    add_action( 'rtp_hook_after_header', 'custom_hook_after_header' );
	    function remove_parent_actions() {
	    remove_action( 'rtp_hook_after_header','rtp_default_nav_menu' );
	    }
	    add_action(  'init', 'remove_parent_actions'  );
Status API Training Shop Blog About Pricing

    
    function custom_hook_before_header() { ?>
    <p>This is before #header</p><?php
    }
    add_action( 'rtp_hook_before_header', 'custom_hook_before_header' );


### rtp_hook_before_logo


Adds content before site logo.


#### Example



    
    function custom_hook_before_logo() { ?>
    <p>This is before Logo</p><?php
    }
    add_action( 'rtp_hook_before_logo', 'custom_hook_before_logo' );
