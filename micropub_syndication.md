
Fires when syndication targets are requested for a post.

## Auto-generated Example

```php
/**
 * Fires when syndication targets are requested for a post.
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
- *`array`* `$syndicate_to` Array of syndication target UIDs.

## Files

- [includes/rest/class-endpoint-controller.php:195](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/rest/class-endpoint-controller.php#L195)
```php
\do_action( 'micropub_syndication', $args['ID'], $synd_requested )
```



[← All Hooks](Hooks)
