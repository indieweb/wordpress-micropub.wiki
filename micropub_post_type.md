
Filters the post type for a Micropub post.

## Auto-generated Example

```php
/**
 * Filters the post type for a Micropub post.
 *
 * @param string $string 
 * @param array  $input 
 * @return string The filtered value.
 */
function my_micropub_post_type_callback( string string, array $input ) {
    // Your code here.
    return string;
}
add_filter( 'micropub_post_type', 'my_micropub_post_type_callback', 10, 2 );
```

## Parameters

- *`string`* `string` $post_type The post type. Default 'post'. Other variable names: `$post`
- *`array`* `$input` The Micropub request input.

## Files

- [includes/rest/class-endpoint-controller.php:480](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/rest/class-endpoint-controller.php#L480)
```php
\apply_filters( 'micropub_post_type', 'post', $this->input )
```



[← All Hooks](Hooks)
