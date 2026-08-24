
Filters the Micropub query response.

## Auto-generated Example

```php
/**
 * Filters the Micropub query response.
 *
 * @param array|Error $resp 
 * @param array       $input 
 * @return array|Error The filtered value.
 */
function my_micropub_query_callback( array|Error $resp, array $input ) {
    // Your code here.
    return $resp;
}
add_filter( 'micropub_query', 'my_micropub_query_callback', 10, 2 );
```

## Parameters

- *`array|Error`* `$resp` The query response.
- *`array`* `$input` The Micropub request input.

## Files

- [includes/rest/class-endpoint-controller.php:261](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/rest/class-endpoint-controller.php#L261)
```php
\apply_filters( 'micropub_query', $resp, $this->input )
```



[← All Hooks](Hooks)
