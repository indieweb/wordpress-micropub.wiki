
This filter is documented above.

## Auto-generated Example

```php
/**
 * This filter is documented above.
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

- [includes/rest/class-endpoint-controller.php:520](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/rest/class-endpoint-controller.php#L520)
```php
\apply_filters( 'micropub_post_content', $post_content, $this->input )
```

- [includes/rest/class-endpoint-controller.php:659](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/rest/class-endpoint-controller.php#L659)
```php
\apply_filters( 'micropub_post_content', $post_content, $this->input )
```



[← All Hooks](Hooks)
