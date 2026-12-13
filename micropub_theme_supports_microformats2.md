
Filters whether the theme provides its own microformats2 markup.

Themes declare support via add_theme_support( 'microformats2' ).
Plugins or themes that add an e-content wrapper without declaring
support can return true here to prevent a duplicate wrapper.

## Auto-generated Example

```php
/**
 * Filters whether the theme provides its own microformats2 markup.
 * 
 * Themes declare support via add_theme_support( 'microformats2' ).
 * Plugins or themes that add an e-content wrapper without declaring
 * support can return true here to prevent a duplicate wrapper.
 *
 * @param bool $supports 
 * @return bool The filtered value.
 */
function my_micropub_theme_supports_microformats2_callback( bool $supports ) {
    // Your code here.
    return $supports;
}
add_filter( 'micropub_theme_supports_microformats2', 'my_micropub_theme_supports_microformats2_callback' );
```

## Parameters

- *`bool`* `$supports` Whether the theme supports microformats2.

## Files

- [includes/class-render.php:94](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/class-render.php#L94)
```php
\apply_filters( 'micropub_theme_supports_microformats2', \current_theme_supports( 'microformats2' ) )
```



[← All Hooks](Hooks)
