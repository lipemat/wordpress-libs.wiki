## There are many breaking changes when going from [V3](https://github.com/lipemat/wordpress-libs/releases/tag/3.0.0) to [V4](https://github.com/lipemat/wordpress-libs/releases/tag/4.0.0).

Changes should be covered using the `doing_it_wrong` or `deprecated` mechanisms built into WP core. Be sure to update to the latest V3 version first with `WP_DEBUG` on and fix any notices. 

### User Term Fields
By default CMB2 stores the values for taxonomy based user fields via `set_object_terms`. While this works in many cases, it has a potential to conflict with the posts table thus reducing database reliability. Going forward, any taxonomy fields registered for users will by default use the user meta API to handle data. 

For existing fields using the object terms system call `store_user_terms_in_meta( false )` when registering the fields.

### Styles Class
The `Theme\Styles` class has been completely removed in favor of using the `Theme\Resources` class.
