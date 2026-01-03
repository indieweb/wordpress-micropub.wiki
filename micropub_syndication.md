
Fires when syndication targets are requested for a post.

Called only if there are syndication targets for the post.

added using the `micropub_syndicate-to` filter.

## Auto-generated Example

```php
/**
 * Fires when syndication targets are requested for a post.
 * 
 * Called only if there are syndication targets for the post.
 * 
 * added using the `micropub_syndicate-to` filter.
 *
 * @param int   $post_id 
 * @param array $syndicate_to 
 */
function my_micropub_syndication_callback( int $post_id, array $syndicate_to ) {
    // Your code here.
}
add_action( 'micropub_syndication', 'my_micropub_syndication_callback', 10, 2 );
```

## Parameters

- *`int`* `$post_id` The post ID.
- *`array`* `$syndicate_to` Array of UIDs that are verified as one or more of the UIDs

## Files

- [includes/class-micropub-endpoint.php:291](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/class-micropub-endpoint.php#L291)
```php
do_action( 'micropub_syndication', $args['ID'], $synd_requested )
```



[← All Hooks](Hooks)
