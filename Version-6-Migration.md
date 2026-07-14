Version 6 is a major release with many breaking changes. This guide to show you how to migrate your project from version 5 to version 6.

> It is strongly recommended to use PHPStan to detect changes.

## Getting Started
The majority of changes have called out using `_deprecated` functions and phpdocs in version 5.10.0 of the library. It is recommended to follow this procedure before updating to version 6.
1. Update to version 5.10.*
2. Enable `WP_DEBUG`.
3. Return `true` on the `deprecated_class_trigger_error` filter (_if applicable_).
4. Run through your normal unit/regression testing and follow any prompts from the `_deprecated` system.

## WordPress Version Change
6.6.0 is now the minimum supported version of WordPress core.

## PHP Version Change
PHP 8.4 is now the minimum supported version. This was done to support async visibility in class properties and therefore cleanup a lot of associative array spaghetti. 

## CMB2 Field Registering - Meta and Settings Classes
1. All previously public properties have been made protected in favor of using the methods with the same name as the properties.
2. Some of the `Registered` barely used methods have been removed. Unlikely to affect you.
3. `Default_Callback` class has been moved to `Field\Default_Callback`
4. `Field_Type` class has been moved to `Field\Field_Type`.
5. `Event_Callbacks` class has been moved to `Field\Event_Callbacks`.
6. `BoxType` trait has been moved to `Box\BoxType`.
7. `Display` trait has been moved to `Field\Display`.
8. All `callable` have been changed to `\Closure`. migrate existing usage via first class callable.
9. Removed `\Lipe\Lib\CMB2\Variation\Taxonomy::store_user_terms_in_meta` in favor of `\Lipe\Lib\CMB2\Variation\Taxonomy::store_terms_in_meta`

## Theme Common Classes
1. All deprecated Handle class constants have been removed.
2. The `Resources::unpkg_integrity` method has been removed.
3. The `Resources::use_cdn_for_resources` method has been removed.
4. `ResourceHandles` interface now requires a `get_manifest` method.
5. The `CSS_ENUM_HANDLE` constant has been removed from `Common`. Use `CSS_ENUMS` and define a proper `dist_path` for `SCRIPT_DEBUG` true and false.
6. The `Enqueue::get_manifest` method has been removed in favor of using the `get_manifest` method on the `ResourceHandles.`

### CSS_Modules enum
- The `CSS_ENUM_HANDLE` constant has been removed
- CSS_ENUM is now implemented as a **handle case** in the `ResourceHandles` enum (not a constant reference)

#### Why This Matters
- The theme build process (`yarn dist`) generates `module-enums.php` containing a PHP enum of CSS class names
- During bootstrap (PHPUnit, WordPress init), the ResourceHandles loader uses the `file()` and `dist_path()` methods to locate and require this generated PHP file
- Without proper `dist_path()` branching on SCRIPT_DEBUG, the loader cannot find the correct CSS enum file in production vs. development

#### Migration Steps Required

##### 1. Add CSS_ENUM Case to ResourceHandles
```php
enum ResourceHandles implements \Lipe\Lib\Resource\ResourceHandles {
    case CSS_ENUM = Common::CSS_ENUMS;  // New case for v6
    // ... other cases
}
```

##### 2. Update boilerplate() Method
Ensure CSS_ENUM is included in the BOILER_PCSS array:
```php
private function boilerplate(): string {
    return match ( $this ) {
        // ... other cases
        self::CSS_ENUM => BOILER_PCSS,
        // ... more cases
    };
}
```
See `Starting Point` repository's `Handles.php` for a complete implementation example.

##### 3. Add file() Method Case
Handle both dev and production CSS enum files:
```php
private function file(): string {
    return match ( $this ) {
        // ... other cases
        self::CSS_ENUM => SCRIPT_DEBUG ? 'module-enums.php' : 'module-enums.min.inc',
        // ... more cases
    };
}
```

##### 4. Update dist_path() Method
CSS_ENUM requires different paths for dev and production:
```php
private function dist_path(): string {
    return match ( $this ) {
        // ... other cases
        self::CSS_ENUM => SCRIPT_DEBUG ? 'css/' : 'css/dist/',
        // ... more cases
    };
}
```

## Logger
1. Killed 'WithContext` interface in favor of combining with `Handle.
2. `Handle` interface now requires `provide_context` method.

## Moved Classes
1. `\Lipe\Lib\Post_Type\Custom_Post_Type` is now `\Lipe\Lib\Post_Type\Post_Type`
2. `\Lipe\Lib\Post_Type\Custom_Post_Type\Register_Post_Type` is now `\Lipe\Lib\Post_Type\Register_Post_Type`

## Killed Methods
1. `\Lipe\Lib\Util\Arrays::find_index` use native PHP `array_find_key`.
2. `\Lipe\Lib\Util\Arrays::find` use native PHP `array_find`.

## PHPStan Template
1. The `\Lipe\Lib\Container\Factory` no longer uses a PHPStan template as version 4.5.0 of phpstan automatically detects. To avoid PHPStan warnings, remove an `@use` statements.

