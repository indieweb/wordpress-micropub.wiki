
This filter is documented in includes/class-micropub-endpoint.php

## Auto-generated Example

```php
/**
 * This filter is documented in includes/class-micropub-endpoint.php.
 *
 * @param string $post_content 
 * @param array  $input 
 * @return string The filtered value.
 */
function my_micropub_post_content_callback( string $post_content, array $input ) {
    // Your code here.
    return $post_content;
}
add_filter( 'micropub_post_content', 'my_micropub_post_content_callback', 10, 2 );
```

## Parameters

- *`string`* `$post_content` The post content.
- *`array`* `$input` The Micropub request input.

## Files

- [includes/class-micropub-endpoint.php:540](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/class-micropub-endpoint.php#L540)
```php
apply_filters( 'micropub_post_content', $post_content, static::$input )
```

- [includes/class-micropub-endpoint.php:686](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/class-micropub-endpoint.php#L686)
```php
apply_filters( 'micropub_post_content', $post_content, static::$input )
```



[← All Hooks](Hooks)
