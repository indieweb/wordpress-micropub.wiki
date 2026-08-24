
Filters the taxonomy input for a Micropub post.

## Auto-generated Example

```php
/**
 * Filters the taxonomy input for a Micropub post.
 *
 * @param array $tax_input 
 * @param array $input 
 * @return array The filtered value.
 */
function my_micropub_tax_input_callback( array $tax_input = null, array $input ) {
    // Your code here.
    return null;
}
add_filter( 'micropub_tax_input', 'my_micropub_tax_input_callback', 10, 2 );
```

## Parameters

- *`array|null`* `$tax_input` Taxonomy terms to set.
- *`array`* `$input` The Micropub request input.

## Files

- [includes/rest/class-endpoint-controller.php:488](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/rest/class-endpoint-controller.php#L488)
```php
\apply_filters( 'micropub_tax_input', null, $this->input )
```



[← All Hooks](Hooks)
