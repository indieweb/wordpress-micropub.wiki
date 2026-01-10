## Auto-generated Example

```php
/**
 * Callback function for the 'indieauth_response' filter.
 *
 * @param mixed $ret 
 * @return mixed The filtered value.
 */
function my_indieauth_response_callback( $ret ) {
    // Your code here.
    return $ret;
}
add_filter( 'indieauth_response', 'my_indieauth_response_callback' );
```

## Parameters

- `$ret`

## Files

- [includes/functions.php:92](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/functions.php#L92)
```php
apply_filters( 'indieauth_response', null )
```



[← All Hooks](Hooks)
