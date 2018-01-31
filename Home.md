Welcome to the wp-graphql wiki! These are Gina's notes-in-progress as I learn wp-graphql.

For reference:

* [Questions about Auth and Security](https://github.com/wp-graphql/wp-graphql/issues/373)


## Add Custom Fields to Core WP_Post Schema

[source](https://github.com/wp-graphql/wp-graphql/wiki/Extending-and-Customizing)

Four attributes are used to add a field:

* A slug for the field (key in the $fields array)
* A type indicating data type
* A description for the auto-documenting functionality in wp-graphql
* A resolve containing a callback (the current node object is available as the method parameter).

```php
add_action( 'graphql_post_fields', function( $fields ) {
	$fields['social_stats'] = [
		'type' => \WPGraphQL\Types::string(),
		'description' => __( 'A JSON string containing share counts from FB, Twitter, etc' ),
		'resolve' => function( \WP_Post $post ) {
			return get_post_meta( $post->id, 'social_stats', true );
		},
	];

	return $fields;
} );
```

For custom post types, use `graphql_{type_name}_fields`.

## Add a Custom Query Arg

[source](https://github.com/wp-graphql/wp-graphql/issues/287#issuecomment-341930784)

```php
add_filter( 'graphql_queryArgs_fields', function( $fields ) {
	$fields['metaKey'] = [
		'type' => \WPGraphQL\Types::string(),
		'description' => __( 'Show posts with a specific meta_key.', 'your-custom-plugin' ),
	];
	return $fields;
} );
```

## Order Results by Custom Field

[source](https://github.com/wp-graphql/wp-graphql/issues/287#issuecomment-341930784)

```php
add_filter( 'graphql_orderby_values', function( $values ) {
	$values['META_VALUE'] = [
		'value'       => 'meta_value',
		'description' => __( 'Order by meta_value', 'your-custom-plugin' ),
	];
	$values['META_VALUE_NUM'] = [
		'value'       => 'meta_value_num',
		'description' => __( 'Order by meta_value_num', 'your-custom-plugin' ),
	];
	return $values;
} );
```

## Add Capability Checks to Fields

[source](https://github.com/wp-graphql/wp-graphql/wiki/Extending-and-Customizing)

```php
add_filter( 'graphql_root_queries', function( $fields ) {
	$defaultResolver = $fields['generalSettings']['resolve'];
	if ( current_user_can( 'eat_potato_chips' ) ) {
		$fields['generalSettings']['resolve'] = $defaultResolver;
	} else {
		$fields['generalSettings']['resolve'] = function() { throw new \Exception( 'You cannot do this brotato chip!' ); };
	}
	return $fields;
} );

```

## Filter the query args for the PostObjectConnection to translate a metaKey arg to an arg usable by WP_Query

[source](https://github.com/wp-graphql/wp-graphql/issues/287#issuecomment-341930784)

```php
add_filter( 'graphql_post_object_connection_query_args', function( $query_args, $source, $args, $context, $info ) {
	if ( ! empty( $args['where']['metaKey'] ) ) {
       $query_args['meta_key'] = esc_html( $args['where']['metaKey'] );
    }
    return $query_args;
}, 10, 5 );
```

## Expose Custom Post Type or Custom Taxonomy to GraphQL Query

[source](https://github.com/wp-graphql/wp-graphql/wiki/Extending-and-Customizing)

When adding a Custom Post Type, three attributes are used to expose the Object to wp-graphql.

* show_in_graphql - boolean
* graphql_single_name - string
* graphql_plural_name - string

### Post Type

```php
add_action( 'init', function() {
	register_post_type( 'book', [
		'label' => __( 'Books', 'wp-graphql-publishers' ),
		'supports' => [ 'title', 'editor', 'custom-fields' ],
		'public' => true,
		'show_in_graphql' => true,
		'graphql_single_name' => 'book',
		'graphql_plural_name' => 'books',
	] );
} );
```

### Taxonomy

```php
add_action( 'init', function() {
	register_taxonomy( 'genre', 'book', [
		'label' => __( 'Genre' ),
		'public' => true,
		'show_in_graphql' => true,
		'graphql_single_name' => 'genre',
		'graphql_plural_name' => 'genres',
		'hierarchical' => true,
	]);
} );
```

## Debug

You can now add define( 'GRAPHQL_DEBUG', true ); in your wp-config.php to enable more friendly debug errors to be returned in GraphiQL. Many errors that are returned as Internal Server Error by default show more helpful errors with GRAPHQL_DEBUG enabled.


## Add Password-Protection to Post Fields

Jason [says](https://wp-graphql.slack.com/archives/C3NM1M291/p1516988816000187):

> I will handle it a bit differently in the core plugin, like we discussed where fields can define `isPasswordProtected`, but for now I think [this below] (with your own customizations, likely) should work

```php
add_filter( 'graphql_field_definition', function( $field_definition, $type_name ) {

    if ( ! empty( $field_definition->config['type']->name ) && 'RootQuery' === $type_name && 'Post' === $field_definition->config['type']->name ) {

        $added_args[] = new \GraphQL\Type\Definition\FieldArgument([
            'name' => 'password',
            'type' => \WPGraphQL\Types::string(),
            'description' => __( 'Enter a password for the post', 'wp-graphql' ),
        ]);

        $field_definition->args = array_merge( $added_args, $field_definition->args );
        $field_resolver = $field_resolver = ! empty( $field_definition->resolveFn ) ? $field_definition->resolveFn : null;
        $field_definition->resolveFn = function( $source, $args, $context, $info ) use ( $field_resolver ) {

            if ( null === $field_resolver || ! is_callable( $field_resolver ) ) {
                $post = \GraphQL\Executor\Executor::defaultFieldResolver( $source, $args, $context, $info );
            } else {
                $post = call_user_func( $field_resolver, $source, $args, $context, $info );
            }

            if ( ! empty( $args['password'] ) && $post->post_password === $args['password'] ) {
                $post->post_password = null;
            }

            return $post;

        };

    }

    return $field_definition;

}, 99, 2 );

add_filter( 'graphql_post_fields', function( $fields ) {

    $allowed_fields_without_password = [ 'id', 'title', 'date', 'dateGmt' ];

    foreach ( $fields as $key => $field ) {

        if ( ! in_array( $key, $allowed_fields_without_password ) ) {

           $resolver = $fields[ $key ]['resolve'];
           $fields[ $key ]['resolve'] = function( $post, $args, $context, $info ) use ( $resolver ) {

              if ( ! empty( $post->post_password ) ) {
                  throw new \GraphQL\Error\UserError( __( 'This field is password protected. Either no password was entered or the password is incorrect', 'wp-graphql' ) );
              } else {
                  return $resolver( $post, $args, $context, $info );
              }

           };

        }

    }

    return $fields;

} );
```