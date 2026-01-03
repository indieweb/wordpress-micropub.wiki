
Filters the Micropub request before processing.

Called before handling a Micropub request. Returns `$input`, possibly modified.

If the request was form-encoded or a multipart file upload,
it's converted to JSON format.

## Auto-generated Example

```php
/**
 * Filters the Micropub request before processing.
 * 
 * Called before handling a Micropub request. Returns `$input`, possibly modified.
 * 
 * If the request was form-encoded or a multipart file upload,
 * it's converted to JSON format.
 *
 * @param array $input 
 * @return array The filtered value.
 */
function my_before_micropub_callback( array $input ) {
    // Your code here.
    return $input;
}
add_filter( 'before_micropub', 'my_before_micropub_callback' );
```

## Parameters

- *`array`* `$input` Associative array, the Micropub request in JSON format.

## Files

- [includes/class-micropub-endpoint.php:154](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/class-micropub-endpoint.php#L154)
```php
apply_filters( 'before_micropub', static::$input )
```



[← All Hooks](Hooks)
