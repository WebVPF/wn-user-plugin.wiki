There is an `Auth` facade you may use for common tasks, it primarily inherits the `Winter\Storm\Auth\Manager` class for functionality.

You may use `Auth::register` to register an account:

```php
$user = Auth::register([
    'name' => 'Some User',
    'email' => 'some@website.tld',
    'password' => 'changeme',
    'password_confirmation' => 'changeme',
]);
```

The second argument can specify if the account should be automatically activated:

```php
// Auto activate this user
$user = Auth::register([...], true);
```

The `Auth::check` method is a quick way to check if the user is signed in.

```php
// Returns true if signed in.
$loggedIn = Auth::check();
```

To return the user model that is signed in, use `Auth::getUser` instead.

```php
// Returns the signed in user
$user = Auth::getUser();
```

You may authenticate a user by providing their login and password with `Auth::authenticate`.

```php
// Authenticate user by credentials
$user = Auth::authenticate([
    'login' => post('login'),
    'password' => post('password')
]);
```

The second argument is used to store a non-expire cookie for the user.

```php
$user = Auth::authenticate([...], true);
```

You can also authenticate as a user simply by passing the user model along with `Auth::login`.

```php
// Sign in as a specific user
Auth::login($user);
```

The second argument is the same.

```php
// Sign in and remember the user
Auth::login($user, true);
```

You may look up a user by their login name using the `Auth::findUserByLogin` method.

```php
$user = Auth::findUserByLogin('some@email.tld');
```
