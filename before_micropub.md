
Filters the Micropub request before processing.

## Auto-generated Example

```php
/**
 * Filters the Micropub request before processing.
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

- *`array`* `$input` The Micropub request input.

## Files

- [includes/rest/class-endpoint-controller.php:382](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/rest/class-endpoint-controller.php#L382)
```php
\apply_filters( 'before_micropub', $this->input )
```



[← All Hooks](Hooks)
