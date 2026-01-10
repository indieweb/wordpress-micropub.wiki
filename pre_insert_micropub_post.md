
Filters the arguments for wp_insert_post before insertion.

## Auto-generated Example

```php
/**
 * Filters the arguments for wp_insert_post before insertion.
 *
 * @param array $args 
 * @return array The filtered value.
 */
function my_pre_insert_micropub_post_callback( array $args ) {
    // Your code here.
    return $args;
}
add_filter( 'pre_insert_micropub_post', 'my_pre_insert_micropub_post_callback' );
```

## Parameters

- *`array`* `$args` Arguments to be passed to wp_insert_post.

## Files

- [includes/rest/class-endpoint-controller.php:659](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/rest/class-endpoint-controller.php#L659)
```php
\apply_filters( 'pre_insert_micropub_post', $args )
```



[← All Hooks](Hooks)
