
Filters the suggested title for a Micropub post.

Allows a suggested title to be generated. This can be used either to generate
the post slug or for individuals who want to use it to set a WordPress title.

## Auto-generated Example

```php
/**
 * Filters the suggested title for a Micropub post.
 * 
 * Allows a suggested title to be generated. This can be used either to generate
 * the post slug or for individuals who want to use it to set a WordPress title.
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

- *`string`* `$title` The suggested title. Default empty string.
- *`array`* `$properties` The MF2 properties from the Micropub request.

## Files

- [includes/class-micropub-endpoint.php:778](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/class-micropub-endpoint.php#L778)
```php
apply_filters( 'micropub_suggest_title', '', $props )
```



[← All Hooks](Hooks)
