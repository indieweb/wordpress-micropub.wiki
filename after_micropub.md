
This action is documented in includes/class-micropub-endpoint.php

## Auto-generated Example

```php
/**
 * This action is documented in includes/class-micropub-endpoint.php.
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

- *`array`* `$input` Associative array, the Micropub request in JSON format.
- *`array`* `$wp_args` For creates and updates, the arguments passed to wp_insert_post

## Files

- [includes/class-micropub-endpoint.php:279](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/class-micropub-endpoint.php#L279)
```php
do_action( 'after_micropub', static::$input, $args )
```

- [includes/class-micropub-endpoint.php:438](https://github.com/indieweb/wordpress-micropub/blob/trunk/includes/class-micropub-endpoint.php#L438)
```php
do_action( 'after_micropub', static::$input, null )
```



[← All Hooks](Hooks)
