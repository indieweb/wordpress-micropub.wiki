
Filters the post type for a Micropub post.

Called during the creation of a Micropub post. Defaults to 'post' but allows
for setting Micropub posts to a custom post type.

## Auto-generated Example

```php
/**
 * Filters the post type for a Micropub post.
 * 
 * Called during the creation of a Micropub post. Defaults to 'post' but allows
 * for setting Micropub posts to a custom post type.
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

- [includes/class-micropub-endpoint.php:514](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/class-micropub-endpoint.php#L514)
```php
apply_filters( 'micropub_post_type', 'post', static::$input )
```



[← All Hooks](Hooks)
