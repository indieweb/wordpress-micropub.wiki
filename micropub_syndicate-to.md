
Filters the list of syndication targets.

Called to generate the list of `syndicate-to` targets to return in response to a query.

## Auto-generated Example

```php
/**
 * Filters the list of syndication targets.
 * 
 * Called to generate the list of `syndicate-to` targets to return in response to a query.
 *
 * @param array $synd_urls 
 * @param int   $user_id 
 * @param array $input 
 * @return array The filtered value.
 */
function my_micropub_syndicate-to_callback( array $synd_urls, int $user_id, array $input ) {
    // Your code here.
    return $synd_urls;
}
add_filter( 'micropub_syndicate-to', 'my_micropub_syndicate-to_callback', 10, 3 );
```

## Parameters

- *`array`* `$synd_urls` Array of syndication target URLs. Empty by default.
- *`int`* `$user_id` The user ID.
- *`array`* `$input` The Micropub request input.

## Files

- [includes/class-micropub-endpoint.php:315](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/class-micropub-endpoint.php#L315)
```php
apply_filters( 'micropub_syndicate-to', array(), $user_id, $input )
```



[← All Hooks](Hooks)
