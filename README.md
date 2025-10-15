# 🧭 Laravel 12 --- API Setup & Error Handling Guide

## ⚙️ 1. Install API Route

``` bash
php artisan install:api
```

> ✅ This creates the `routes/api.php` file (if not already present) and
> sets up default API routes.

You can then define your routes inside **`routes/api.php`**:

``` php
use App\Http\Controllers\Api\ContactController;
use Illuminate\Http\Request;
use App\Helpers\ResponseHelper;

// Example route
Route::post('/contact', [ContactController::class, 'send'])->name('contact');

// Handle 404 for undefined routes
Route::fallback(function (Request $request) {
    return ResponseHelper::error(404, 'Route not found', null);
});
```

------------------------------------------------------------------------

## 🧱 2. Migrations

Create a new migration file:

``` bash
php artisan make:migration create_students_table
```

> ✨ This creates a migration file where you define your database
> schema.

Run the migration to apply it to your database:

``` bash
php artisan migrate
```

------------------------------------------------------------------------

## 📦 3. Model

Create a new model for your table:

``` bash
php artisan make:model Student
```

Example `app/Models/Student.php`:

``` php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Student extends Model
{
    protected $fillable = [
        'name',
        'email',
        'course',
    ];
}
```

> 🔹 `$fillable` allows **mass assignment** (bulk updates or inserts).

------------------------------------------------------------------------

## 🧩 4. Controller (API Resource)

Create a controller for API routes:

``` bash
php artisan make:controller Api/StudentController --api --resource
```

Import the model and use it inside your controller:

``` php
namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use App\Models\Student;
use App\Helpers\ResponseHelper;

class StudentController extends Controller
{
    public function index()
    {
        $students = Student::all();
        return ResponseHelper::success(200, 'All students fetched', $students);
    }

    // Add store, show, update, destroy methods as needed...
}
```

------------------------------------------------------------------------

## 🚨 5. Global Error Handling

Edit **`bootstrap/app.php`**, under:

``` php
->withExceptions(function ($exceptions) {
```

Add the following inside:

``` php
$exceptions->render(function (Illuminate\Auth\AuthenticationException $e, $request) {
    return \App\Helpers\ResponseHelper::error(401, 'Authentication failed. Please log in again.');
});

$exceptions->render(function (Illuminate\Validation\ValidationException $e, $request) {
    return \App\Helpers\ResponseHelper::error(422, 'Validation failed', $e->errors());
});

$exceptions->render(function (Symfony\Component\HttpKernel\Exception\NotFoundHttpException $e, $request) {
    return \App\Helpers\ResponseHelper::error(404, 'The requested route was not found.', null);
});

$exceptions->render(function (Symfony\Component\HttpKernel\Exception\MethodNotAllowedHttpException $e, $request) {
    return \App\Helpers\ResponseHelper::error(405, 'Method not allowed for this route.', null);
});

$exceptions->render(function (Throwable $e, $request) {
    return \App\Helpers\ResponseHelper::error(500, 'Something went wrong on the server.', null);
});
```

------------------------------------------------------------------------

  ## ⚙️CORS handling

  ## ⚙️ Step 1: Install Laravel CORS

  ```bash
  php artisan config:publish cors
  ```
## 🧩 Step 2: Configure config/cors.php

```php
return [

    'paths' => ['api/*', 'sanctum/csrf-cookie'],

    'allowed_methods' => ['*'],  // Allow all methods (GET, POST, PUT, DELETE, etc.)

    'allowed_origins' => ['*'],  // Allow all origins (change to your frontend URL for production)

    'allowed_origins_patterns' => [],

    'allowed_headers' => ['*'],  // Allow all headers

    'exposed_headers' => [],

    'max_age' => 0,

    'supports_credentials' => true, // Needed if using cookies/tokens
];
```
## ✅ Tip for production:
### Replace '*' in 'allowed_origins' with your actual frontend URL:
```php
'allowed_origins' => ['https://yourfrontend.com'],


```
## ⚙️ Step 3: Register Global CORS Middleware

### Open:
```bash
    bootstrap/app.php
```
  ###  Find this part:->withMiddleware() under this function  Add this:

  ```phph
  $middleware->api(prepend: [
    HandleCors::class,
  ]);
  ```

### 🚀 Step 4: Clear and Cache Config
```bash
php artisan config:clear
php artisan route:clear
php artisan cache:clear
```
---

## ✅ Summary

  ---------------------------------------------------------------------------------------------------------------------
  Task           Command                                                                Description
  -------------- ---------------------------------------------------------------------- -------------------------------
  Create API     `php artisan install:api`                                              Sets up API routing file
  routes                                                                                

  Create         `php artisan make:migration create_students_table`                     Defines database schema
  migration                                                                             

  Run migrations `php artisan migrate`                                                  Applies schema changes

  Create model   `php artisan make:model Student`                                       Defines table model

  Create         `php artisan make:controller Api/StudentController --api --resource`   Creates API resource controller
  controller                                                                            

  Handle global  Edit `bootstrap/app.php`                                               Adds centralized error handling
  errors                                                                                
  ---------------------------------------------------------------------------------------------------------------------

