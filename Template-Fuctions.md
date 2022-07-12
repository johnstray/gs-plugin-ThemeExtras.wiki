There are 3 main functions that GetSimple CMS theme developers can use to make their theme compatible with this plugin and use its functionality.

When developing themes, it is strongly recommended that you first determine if the following functions are available before calling them, as not everyone will have this plugin installed. Failing to check may result in a PHP fatal error of calling an undefined function, which may cause PHP to render a blank page or an error message. For example, you could do this:

```php
if ( function_exists('get_theme_config') ) 
{
    get_theme_config();
}
```


### Get Theme Config

```php
get_theme_config( string $theme = '' ): array
```

This function is used to get the currently configured configuration option values for the given theme as an array which a theme developer can then use with their theme templates. It is possible to manually specify the theme name to get the current config for that particular theme.

### Get Page Custom Field

```php
get_page_custom_field( string $field, string $page = '', bool $echo = true ): string
```

This function is used to get the value of the given custom field for the given page. It has the following options:
- `$field` - The custom field to get the value for
- `$page` - (optional) The page to get the custom field value from, default is the current page
- `$echo` - (optional) If set to True, will echo the return value to the page

### Get Blog Custom Field

```php
get_blog_custom_field( string $field, string $post = '', bool $echo = true ): string
```

This function is used to get the value of the given custom field for the given page. It has the following options:
- `$field` - The custom field to get the value for
- `$post` - (recommended) The post to get the custom field value from, default is the current post
- `$echo` - (optional) If set to True, will echo the return value to the page

