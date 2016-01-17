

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


### rtp_hook_after_logo


Adds content after site logo.


#### Example



    
    function custom_hook_after_logo() { ?>
    <p>This is after Logo</p><?php
    }
    add_action( 'rtp_hook_after_logo', 'custom_hook_after_logo' );



### rtp_hook_begin_primary_menu


Adds content at the before primary navigation.


#### Example



    
    function custom_rtp_hook_begin_primary_menu() { ?>
    <p>This content add before primary navigation.</p><?php
    }
    add_action( 'rtp_hook_begin_primary_menu', 'custom_rtp_hook_begin_primary_menu' );



### rtp_hook_end_primary_menu


Adds content after primary navigation.


#### Example



    
    function custom_rtp_hook_end_primary_menu() { ?>
    <p>This content add after primary navigation.</p><?php
    }
    add_action( 'rtp_hook_end_primary_menu', 'custom_rtp_hook_end_primary_menu' );


### rtp_hook_before_content_wrapper


Adds content after end of #header-wrapper and before #content-wrapper.


#### Example



    
    function custom_rtp_hook_before_content_wrapper() { ?>
    <p>This content is before #content-wrapper.</p><?php
    }
    add_action( 'rtp_hook_before_content_wrapper', 'custom_rtp_hook_before_content_wrapper' );


### rtp_hook_begin_content_wrapper


Adds content at the beginning of #content-wrapper.


#### Example



    
    function custom_hook_begin_content_wrapper() { ?>
    <p>This is the beginning of #content-wrapper</p><?php
    }
    add_action( 'rtp_hook_begin_content_wrapper', 'custom_hook_begin_content_wrapper' );



### rtp_hook_begin_content


Adds content at the beginning of #content.


#### Example



    
    function custom_hook_begin_content() { ?>
    <p>This is the beginning of #content</p><?php
    }
    add_action( 'rtp_hook_begin_content', 'custom_hook_begin_content' );


### rtp_hook_end_content


Adds content at the end of #content.


#### Example



    
    function custom_hook_end_content() { ?>
    <p>This is the end of #content</p><?php
    }
    add_action( 'rtp_hook_end_content', 'custom_hook_end_content' );


### rtp_hook_begin_post


Adds content at the beginning of every .post.


#### Example



    
    function custom_hook_begin_post() { ?>
    <p>This is the beginning of .post</p><?php
    }
    add_action( 'rtp_hook_begin_post', 'custom_hook_begin_post' );



### rtp_hook_end_post


Adds content at the end of every .post.


#### Example



    
    function custom_hook_end_post() { ?>
    <p>This is the end of .post</p><?php
    }
    add_action( 'rtp_hook_end_post', 'custom_hook_end_post' );



### rtp_hook_begin_post_title


Adds content before every post's title.


#### Example



    
    function custom_hook_begin_post_title() { ?>
    <p>This is before post's title</p><?php
    }
    add_action( 'rtp_hook_begin_post_title', 'custom_hook_begin_post_title' );


### rtp_hook_end_post_title


Adds content after every post's title.


#### Example



    
    function custom_hook_end_post_title() { ?>
    <p>This is after post's title</p><?php
    }
    add_action( 'rtp_hook_end_post_title', 'custom_hook_end_post_title' );



### rtp_hook_post_meta_top


Adds content after .post-title. This is mainly used for the post meta.


#### Example



    
    function custom_hook_post_meta_top() { ?>
    <p>This is post meta top</p><?php
    }
    add_action( 'rtp_hook_post_meta_top', 'custom_hook_post_meta_top' );



### rtp_hook_begin_post_meta_top


Adds content before Top Post Meta Box. Depends on the default applied rtp_hook_post_meta_top hook.


#### Example



    
    function custom_hook_begin_post_meta_top() { ?>
    <p>This is before Top Post Meta Box</p><?php
    }
    add_action( 'rtp_hook_begin_post_meta_top', 'custom_hook_begin_post_meta_top' );



### rtp_hook_end_post_meta_top


Adds content after Top Post Meta Box. By default rtPanel uses this hook to show the edit link. Depends on the default applied rtp_hook_post_meta_top hook.


#### Example



    
    function custom_hook_end_post_meta_top() { ?>
    <p>This is after Top Post Meta Box</p><?php
    }
    add_action( 'rtp_hook_end_post_meta_top', 'custom_hook_end_post_meta_top' );




### rtp_hook_begin_post_meta_bottom


Adds content before Bottom Post Meta Box. Depends on the default applied rtp_hook_post_meta_bottom hook.


#### Example



    
    function custom_hook_begin_post_meta_bottom() { ?>
    <p>This is before Bottom Post Meta Box</p><?php
    }
    add_action( 'rtp_hook_begin_post_meta_bottom', 'custom_hook_begin_post_meta_bottom' );


### rtp_hook_end_post_meta_bottom


Adds content after Bottom Post Meta Box. Depends on the default applied rtp_hook_post_meta_bottom hook.


#### Example



    
    function custom_hook_end_post_meta_bottom() { ?>
    <p>This is after Bottom Post Meta Box</p><?php
    }
    add_action( 'rtp_hook_end_post_meta_bottom', 'custom_hook_end_post_meta_bottom' );





### rtp_hook_begin_post_content


Adds content to the beginning of post content (.post-content).


#### Example



    
    function custom_hook_begin_post_content() { ?>
    <p>This is the before Post Content</p><?php
    }
    add_action( 'rtp_hook_begin_post_content', 'custom_hook_begin_post_content' );




### rtp_hook_end_post_content


Adds content to the end of post content (.post-content).


#### Example



    
    function custom_hook_end_post_content() { ?>
    <p>This is the after Post Content</p><?php
    }
    add_action( 'rtp_hook_end_post_content', 'custom_hook_end_post_content' );



### rtp_hook_comments


This hook holds the comments template section.



### rtp_hook_after_comment_author_avatar


This hook adds the content after author gravatar in comment section.


#### Example



    
    function custom_rtp_hook_after_comment_author_avatar() { ?>
    <p>This is content after author gravatar.</p><?php
    }
    add_action( 'rtp_hook_after_comment_author_avatar', 'custom_rtp_hook_after_comment_author_avatar' );



### rtp_hook_single_pagination


This hook holds the pagination of single post template.


### rtp_hook_archive_pagination


This hook holds the pagination of all archive templates.


### rtp_hook_end_content_wrapper


Adds content at the end of #content-wrapper.


#### Example



    
    function custom_hook_end_content_wrapper() { ?>
    <p>This is the end of #content-wrapper</p><?php
    }
    add_action( 'rtp_hook_end_content_wrapper', 'custom_hook_end_content_wrapper' );




### rtp_hook_after_content_wrapper


Adds content after end of #content-wrapper.


#### Example



    
    function custom_rtp_hook_after_content_wrapper() { ?>
    <p>This content is after #content-wrapper.</p><?php
    }
    add_action( 'rtp_hook_after_content_wrapper', 'custom_rtp_hook_after_content_wrapper' );



### rtp_hook_sidebar


This hook adds content after the end of #content, also it holds the sidebar.


#### Example



    
    function custom_rtp_hook_sidebar() { ?>
    <p>This content is after #content.</p><?php
    }
    add_action( 'rtp_hook_sidebar', 'custom_rtp_hook_sidebar' );




### rtp_hook_begin_sidebar


Adds content at the beginning of the Sidebar (#sidebar).


#### Example



    
    function custom_hook_begin_sidebar() { ?>
    <p>This is at the beginning of the Sidebar</p><?php
    }
    add_action( 'rtp_hook_begin_sidebar', 'custom_hook_begin_sidebar' );



### rtp_hook_sidebar_content


This hook adds content in the right sidebar if widgets are not active. It shows static text, instead of showing blank sidebar.


#### Example



    
    function custom_rtp_hook_sidebar_content() { ?>
    <p>This content will show, when right sidebar widgets are not present.</p><?php
    }
    add_action( 'rtp_hook_sidebar_content', 'custom_rtp_hook_sidebar_content' );


### rtp_hook_end_sidebar


Adds content at the end of the Sidebar (#sidebar).


#### Example



    
    function custom_hook_end_sidebar() { ?>
    <p>This is at the end of the Sidebar</p><?php
    }
    add_action( 'rtp_hook_end_sidebar', 'custom_hook_end_sidebar' );




### rtp_hook_before_footer


Adds content before Footer (#footer).


#### Example



    
    function custom_hook_before_footer() { ?>
    <p>This is the before Footer</p><?php
    }
    add_action( 'rtp_hook_before_footer', 'custom_hook_before_footer' );


### rtp_hook_after_footer


Adds content after Footer (#footer).


#### Example



    
    function custom_hook_after_footer() { ?>
    <p>This is the after Footer</p><?php
    }
    add_action( 'rtp_hook_after_footer', 'custom_hook_after_footer' );



### rtp_hook_begin_footer


Adds content at the beginning of #footer-wrapper.


#### Example



    
    function custom_rtp_hook_begin_footer() { ?>
    <p>This is the beginning of #footer-wrapper.</p><?php
    }
    add_action( 'rtp_hook_begin_footer', 'custom_rtp_hook_begin_footer' );



### rtp_hook_end_footer


Adds content at the end of #footer-wrapper.


#### Example



    
    function custom_rtp_hook_end_footer() { ?>
    <p>This is the end of #footer-wrapper.</p><?php
    }
    add_action( 'rtp_hook_end_footer', 'custom_rtp_hook_end_footer' );



### rtp_hook_end_main_wrapper


Adds content to the end of #main-wrapper.


#### Example



    
    function custom_rtp_hook_end_main_wrapper() { ?>
    <p>This is the end of #main-wrapper.</p><?php
    }
    add_action( 'rtp_hook_end_main_wrapper', 'custom_rtp_hook_end_main_wrapper' );



### rtp_hook_end_body


Adds content at the end of body tag.


#### Example



    
    function custom_rtp_hook_end_body() { ?>
    <p>This is the end of body tag.</p><?php
    }
    add_action( 'rtp_hook_end_body', 'custom_rtp_hook_end_body' );

