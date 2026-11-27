
Filters whether to dynamically render microformats for a Micropub post.

## Auto-generated Example

```php
/**
 * Filters whether to dynamically render microformats for a Micropub post.
 *
 * @param bool    $should 
 * @param WP_Post $post 
 * @return bool The filtered value.
 */
function my_micropub_dynamic_render_callback( bool $should, WP_Post $post ) {
    // Your code here.
    return $should;
}
add_filter( 'micropub_dynamic_render', 'my_micropub_dynamic_render_callback', 10, 2 );
```

## Parameters

- *`bool`* `$should` Whether to dynamically render. Default depends on post state.
- *`WP_Post`* `$post` The post object.

## Files

- [includes/class-render.php:73](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/class-render.php#L73)
```php
\apply_filters( 'micropub_dynamic_render', $should, $post )
```



[← All Hooks](Hooks)
