## Auto-generated Example

```php
/**
 * Callback function for the 'indieauth_scopes' filter.
 *
 * @param mixed $ret 
 * @return mixed The filtered value.
 */
function my_indieauth_scopes_callback( $ret ) {
    // Your code here.
    return $ret;
}
add_filter( 'indieauth_scopes', 'my_indieauth_scopes_callback' );
```

## Parameters

- `$ret`

## Files

- [includes/functions.php:150](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/functions.php#L150)
```php
apply_filters( 'indieauth_scopes', null )
```



[← All Hooks](Hooks)
