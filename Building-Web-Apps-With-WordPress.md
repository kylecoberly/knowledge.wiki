## Folder Hierarchy

* In the root directory, the only file you should touch is `wp-config.php`. Everything else could be rewritten with an upgrade. 
* `/wp-admin` is the admin dashboard, AJAX calls should all go through `admin-ajax.php`
* `/wp-includes` is where the built-in functions are
* `/wp-content` is where all of the customization is
  * `/plugins`
  * `/themes`
  * `/uploads` - Media files
  * `/mu-plugins` - "Must use" - plugins that are autoloaded and don't even show up on the dashboard

## Database Structure

* `wp_options` Table - Sitewide data, plugin settings
  * Functions are in `/wp-includes/option.php`
* `wp_users` - User data, generally managed from dashboard
  * `wp_usermeta` - Extensible user data, use this to add extra attributes without adding more columns to the `wp_users` table
  * Functions are in `/wp-includes/pluggable.php` and `/wp-includes/user.php`
* `wp_posts` - Data for posts, pages, menu items, etc. Type is determined by the `post_type` column.
  * `wp_postmeta` - Extra data for posts, better than adding more columns to `wp_posts`
  * Functions are in `/wp-includes/post.php`
* `wp_comments`
  * `wp_commentmeta` - Extra data for comments, better than adding more columns to `wp_comments`
  * Functions are in `/wp-includes/comment.php`
* `wp_terms` - Stores taxonomies- tags, categories, etc.
  * `wp_termmeta` - Extra data for terms, better than adding more columns to `wp_terms`
  * `wp_term_taxonomy` - Registers new taxonomies
  * `wp_term_relationships` - Stores taxonomy assignments
  * Functions are in `/wp-includes/taxonomy.php`

## Hooks

### Actions

When WP code has a `do_action` function, you can insert your code to run in it using the `add_action` function:

```php
add_action('init', 'some_function_name')
```

### Filters

Filters work on the output of functions, and give you a chance to modify data before it show up on the page or goes into the database:

```php
apply_filters('the_name_of_the_hook, 'a_function_that_will_be_called_with_the_value')
```

## Testing

### PHPUnit

* `composer global require phpunit/phpunit:5.*`
* Test methods must be prefixed with `test_`, and the classes should be suffixed with Test

```php
<?php 

class WP_Meta_VerifyTest extends WP_UnitTestCase
{
    public function setUp()
    {
        parent::setUp();

        $this->class_instance = new WP_Meta_Verify();
    }

    public function test_google_site_verification()
    {

    }

    public function test_bing_site_verification()
    {

    }
}
```

### `wp-cli`

Makes integrating PHPUnit easier

```bash
curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar 
chmod +x wp-cli.phar 
sudo mv wp-cli.phar /usr/local/bin/wp
```

Gives you commands like:

```bash
wp scaffold plugin-tests name-of-plugin-here
```
