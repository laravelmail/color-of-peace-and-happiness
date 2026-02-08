# Color Of Peace And Happiness

A professional, engaging newsletter template for the Healthcare and Education industries focusing on wellness and learning within a community.

![Thumbnail](./thumbnail.png)

## Template Details

- **Industries:** Healthcare, Education
- **Message Type:** Newsletter
- **Tags:** wellness, community, learning

## Files
- `index.html`: The improved, localized, and branded HTML template.
- `template.blade.php`: Ready-to-use Laravel Blade template with `asset()` helpers.
- `assets/`: Directory containing localized images and styles used in the template.

## Usage in Laravel

### 1. Store the Template
Place the `index.html` content in a Blade view (e.g., `resources/views/emails/color-of-peace-and-happiness.blade.php`).

### 2. Handle Assets
Move the content of `assets/` to your public directory (e.g., `public/vendor/mail-templates/color-of-peace-and-happiness/`) and update the paths in the HTML to use the `asset()` helper.

### 3. Send Email
```php
Mail::to($user)->send(new \App\Mail\GenericEmail([
    'view' => 'emails.color-of-peace-and-happiness',
    'data' => [
        // Your dynamic data here
    ]
]));
```

---
*Created with ❤️ by **[LaravelMail.com](https://laravelmail.com)** - Your source for professional email templates.*
