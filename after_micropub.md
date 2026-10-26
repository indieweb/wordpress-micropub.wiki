
This action is documented above.

## Auto-generated Example

```php
/**
 * This action is documented above.
 *
 * @param array $input 
 * @param array $wp_args 
 */
function my_after_micropub_callback( array $input, array $wp_args ) {
    // Your code here.
}
add_action( 'after_micropub', 'my_after_micropub_callback', 10, 2 );
```

## Parameters

- *`array`* `$input` The Micropub request input.
- *`array`* `$wp_args` The WordPress post arguments.

## Files

- [includes/rest/class-endpoint-controller.php:210](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/rest/class-endpoint-controller.php#L210)
```php
\do_action( 'after_micropub', $this->input, $args )
```

- [includes/rest/class-endpoint-controller.php:285](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/rest/class-endpoint-controller.php#L285)
```php
\do_action( 'after_micropub', $this->input, null )
```



[← All Hooks](Hooks)
