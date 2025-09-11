# Code Style Guide

## Core Technologies

- **Framework:** Laravel
- **Language:** PHP
- **Frontend** Vue or Blade with TailwindCSS
- **ORM:** Eloquent

## PHP / Laravel / Nova

### Indentation

- Use 2 spaces for indentation (never tabs)
- Maintain consistent indentation throughout files
- Align nested structures for readability

### String Formatting

- Use single quotes for strings: `'Hello World'`
- Use double quotes only when interpolation is needed

### Best Practices

- use Illuminate\Support\Arr to check and retrieve data from arrays. Example: `$discount = Arr::get($array, 'products.desk.discount', 0);`

### Blade

- Only pass arrays with data to templates.
- Never pass objects to templates.
- Handle business logic in the backend code as much as possible.

### Naming Conventions

- **Methods, Functions and Variables**: Use camelCase (e.g., `userProfile`, `calculateTotal`)
- **Classes and Modules**: Use PascalCase (e.g., `UserProfile`, `PaymentProcessor`)
- **Constants**: Use UPPER_SNAKE_CASE (e.g., `MAX_RETRY_COUNT`)

### Class Types

Use specific types of classes for specific responsibilities.

#### Observers

Description: Acts on Model events
Responsibility: Implements global Model rules
Namespace: \App\Data

Examples:
- Prevents Models from being removed when they are still used (in case a FK check can't prevent the removal) by throwing an Exception.
- Sets a slug attribute based on a title field when the title field is updated.
- Moving post data into the correct attribute before saving.
- Trigger Observers of other Models when the business rules require it.

Observers are **forbidden** to change data on other Models then their own. This will create chaos.

#### Data

Description: Get's data from the database and makes it available using the Service Container
Responsibility: Provides data that needs to be globally available.
Namespace: \App\Data

Example - Data Class:
```php
<?php

namespace App\Data;

class ConfigData extends stdClass
{
	/**
     * Makes loaded data available
     */
	public ?string $someConfigurationValue = null;

    /**
     * Loads data from database
     */
    public function __construct(){}
}

```

Example - Adding Data Class in Service Provider:
```php
// Within a Service Provider's boot method
$this->app->singleton(\App\Data\ConfigData::class, function ($app) {
    return new \App\Data\ConfigData;
});
```

Example - Retrieve value
```php
$value = app(ConfigData::class)->someConfigurationValue;
```

#### Logic

Description: Logic classes are specialized utility classes that extract complex business rules and decision-making logic into reusable static methods, preventing your Controllers and Models from becoming bloated.
Responsibility: Runs Logic that does not typicly belongs to any other type of class.
Namespace: \App\Logic

Each Logic class handles logic for one specific Model or sometimes a category of logic like Routing.

Example:
```php
<?php

namespace App\Logic;

use App\Models\User;

class UserLogic
{
    public static function doSomthing(User $user): string {}
    public static function checkSomthing(User $user, Activity $activity): bool {}
}

```

#### Parsers

Description: Used to parse the given object into a frontend friendly set of values in an array.
Responsibility: Parsing data for the frontend
Namespace: \App\Parsers

Examples:
- `UserParser::get($user)->detailPage()` Returns data for the detail page of the User

### Nova Resources

#### Slugs fields

Example:
```php
// A slug field on the shipping_methods table that is filled based on the title field.
\Laravel\Nova\Fields\Slug::make(__('Slug'), 'slug')
	->from('title')
	->separator('-')
	->sortable()
	->rules('required', 'string', 'max:255', 'unique:shipping_methods,slug,{{resourceId}}')
	->creationRules('unique:shipping_methods,slug')
	->updateRules('unique:shipping_methods,slug,{{resourceId}}')
	->help(__('Unique identifier for the shipping method (auto-generated from title)')),
```

#### Price fields

Example:
```php
\Laravel\Nova\Fields\Currency::make(__('Base Cost'), 'base_costs')
    ->asMinorUnits() // Make sure the prices are stored in the database as cents.
    ->sortable()
    ->filterable()
    ->currency('EUR')
    ->min(0)
    ->step(0.01)
    ->rules('required', 'numeric', 'min:0')
    ->help(__('Base shipping cost (excluding tax)')),
```

## HTML

### Structure Rules

- Use 2 spaces for indentation
- Place nested elements on new lines with proper indentation
- Content between tags should be on its own line when multi-line

### Attribute Formatting

- Place each HTML attribute on its own line
- Align attributes vertically
- Keep the closing `>` on the same line as the last attribute

### Example HTML Structure

```html
<div class="container">
  <header class="flex flex-col space-y-2
                 md:flex-row md:space-y-0 md:space-x-4">
    <h1 class="text-primary dark:text-primary-300">
      Page Title
    </h1>
    <nav class="flex flex-col space-y-2
                md:flex-row md:space-y-0 md:space-x-4">
      <a href="/"
         class="btn-ghost">
        Home
      </a>
      <a href="/about"
         class="btn-ghost">
        About
      </a>
    </nav>
  </header>
</div>
```

## Vue
 
Handle business logic in the backend as much as possible.

## CSS

We always use the latest version of TailwindCSS for all CSS.

### Multi-line CSS classes in markup

- We use a unique multi-line formatting style when writing Tailwind CSS classes in HTML markup, where the classes for each responsive size are written on their own dedicated line.
- The top-most line should be the smallest size (no responsive prefix). Each line below it should be the next responsive size up.
- Each line of CSS classes should be aligned vertically.
- focus and hover classes should be on their own additional dedicated lines.
- We implement one additional responsive breakpoint size called 'xs' which represents 400px.
- If there are any custom CSS classes being used, those should be included at the start of the first line.

**Example of multi-line Tailwind CSS classes:**
```html
<div class="custom-cta bg-gray-50 dark:bg-gray-900 p-4 rounded cursor-pointer w-full
            hover:bg-gray-100 dark:hover:bg-gray-800
            xs:p-6
            sm:p-8 sm:font-medium
            md:p-10 md:text-lg
            lg:p-12 lg:text-xl lg:font-semibold lg:2-3/5
            xl:p-14 xl:text-2xl
            2xl:p-16 2xl:text-3xl 2xl:font-bold 2xl:w-3/4">
  I'm a call-to-action!
</div>
```
