This plugin will fire some global events that can be useful for interacting with other plugins.

- `winter.user.beforeRegister`: Before the user's registration is processed. Passed the `$data` variable by reference to enable direct modifications to the `$data` provided to the `Auth::register()` method.
- `winter.user.register`: The user has successfully registered. Passed the `$user` object and the submitted `$data` variable.
- `winter.user.beforeAuthenticate`: Before the user is attempting to authenticate using the Account component.
- `winter.user.login`: The user has successfully signed in.
- `winter.user.logout`: The user has successfully signed out.
- `winter.user.activate`: The user has activated their own account by email validation.
- `winter.user.deactivate`: The user has opted-out of the site by deactivating their account. This should be used to disable any content the user may want removed.
- `winter.user.reactivate`: The user has reactivated their own account by signing back in. This should revive the users content on the site.
- `winter.user.getNotificationVars`: Fires when sending a user notification to enable passing more variables to the email templates. Passes the `$user` model the template will be for.
- `winter.user.view.extendListToolbar`: Fires when the user listing page's toolbar is rendered.
- `winter.user.view.extendPreviewToolbar`: Fires when the user preview page's toolbar is rendered.

Here is an example of hooking an event:

```php
Event::listen('winter.user.deactivate', function($user) {
    // Hide all posts by the user
});
```

A common requirement is to adapt another to a legacy authentication system. In the example below, the `WordPressLogin::check` method would check the user password using an alternative hashing method, and if successful, update to the new one used by Winter CMS.

```php
Event::listen('winter.user.beforeAuthenticate', function($component, $credentials) {
    $login = array_get($credentials, 'login');
    $password = array_get($credentials, 'password');

    /*
     * No such user exists
     */
    if (!$user = Auth::findUserByLogin($login)) {
        return;
    }

    /*
     * The user is logging in with their old WordPress account
     * for the first time. Rehash their password using the new
     * Winter CMS system.
     */
    if (WordPressLogin::check($user->password, $password)) {
        $user->password = $user->password_confirmation = $password;
        $user->forceSave();
    }
});
```
