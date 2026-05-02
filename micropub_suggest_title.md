
Filters the suggested title for a Micropub post.

## Auto-generated Example

```php
/**
 * Filters the suggested title for a Micropub post.
 *
 * @param string $title 
 * @param array  $properties 
 * @return string The filtered value.
 */
function my_micropub_suggest_title_callback( string $title, array $properties ) {
    // Your code here.
    return $title;
}
add_filter( 'micropub_suggest_title', 'my_micropub_suggest_title_callback', 10, 2 );
```

## Parameters

- *`string`* `$title` The suggested title.
- *`array`* `$properties` The MF2 properties.

## Files

- [includes/rest/class-endpoint-controller.php:762](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/rest/class-endpoint-controller.php#L762)
```php
\apply_filters( 'micropub_suggest_title', '', $props )
```



[← All Hooks](Hooks)
