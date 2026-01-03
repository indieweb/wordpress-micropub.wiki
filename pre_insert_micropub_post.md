
Filters the arguments for wp_insert_post before insertion.

This filters arguments before inserting into the Post Table.
If $args['ID'] is set, this will short circuit insertion to allow for
custom database insertion.

## Auto-generated Example

```php
/**
 * Filters the arguments for wp_insert_post before insertion.
 * 
 * This filters arguments before inserting into the Post Table.
 * If $args['ID'] is set, this will short circuit insertion to allow for
 * custom database insertion.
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

- [includes/class-micropub-endpoint.php:483](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/class-micropub-endpoint.php#L483)
```php
apply_filters( 'pre_insert_micropub_post', $args )
```



[← All Hooks](Hooks)
