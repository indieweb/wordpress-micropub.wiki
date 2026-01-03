
Filters the Micropub query response.

Allows you to replace a query response with your own customized version
to add additional information.

## Auto-generated Example

```php
/**
 * Filters the Micropub query response.
 * 
 * Allows you to replace a query response with your own customized version
 * to add additional information.
 *
 * @param array|WP_Micropub_Error $resp 
 * @param array                   $input 
 * @return array|WP_Micropub_Error The filtered value.
 */
function my_micropub_query_callback( array|WP_Micropub_Error $resp, array $input ) {
    // Your code here.
    return $resp;
}
add_filter( 'micropub_query', 'my_micropub_query_callback', 10, 2 );
```

## Parameters

- *`array|WP_Micropub_Error`* `$resp` The query response.
- *`array`* `$input` The Micropub request input.

## Files

- [includes/class-micropub-endpoint.php:432](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/class-micropub-endpoint.php#L432)
```php
apply_filters( 'micropub_query', $resp, static::$input )
```



[← All Hooks](Hooks)
