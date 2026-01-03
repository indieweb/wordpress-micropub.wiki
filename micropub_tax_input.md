
Filters the taxonomy input for a Micropub post.

Called during the creation of a Micropub post. Defaults to null but allows
for a Micropub post to set a custom taxonomy.

## Auto-generated Example

```php
/**
 * Filters the taxonomy input for a Micropub post.
 * 
 * Called during the creation of a Micropub post. Defaults to null but allows
 * for a Micropub post to set a custom taxonomy.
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

- *`array|null`* `$tax_input` Taxonomy terms to set. Default null.
- *`array`* `$input` The Micropub request input.

## Files

- [includes/class-micropub-endpoint.php:525](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/class-micropub-endpoint.php#L525)
```php
apply_filters( 'micropub_tax_input', null, static::$input )
```



[← All Hooks](Hooks)
