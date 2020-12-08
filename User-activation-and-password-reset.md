# User activation and password reset

## User activation
*Structure of email verification link is not set in stone for now*

When you send signup request `/auth/signup` for the first time, created user will be inactive, and you won't be able to authenticate him. Email with one time verification url will be sent to the user email, with a link that starts activation process. It will contain two parts - url opening mobile app, and query param with backend link, to which post request needs to be sent to activate the user. 

### Customization
You can customize how the whole link will look like by setting `AUTH_CONFIRM_EMAIL_LINK` env variable for the api. Inside it, if you place `{verification_url}` string, it will be replaced with the api link to which POST request will be sent.

Example:
```bash
AUTH_CONFIRM_EMAIL_LINK='open-mobile-app://link?api_url={verification_url}`
````

## Password reset 
*Structure of password resetlink is not set in stone for now*

When you send password reset request (see API docs for that) mail with reset link will be sent. In the same manner as user activation one, it will contain two parts - mobile app opening link, and password reset token. You need to send this token to the `/auth/reset-password` with correct credentials to reset user password. This token can be used only once, do not mistake it with JWT authentication tokens used for authorization processes.

### Customization
You can customize how the whole link will look like by setting `AUTH_RESET_PASSWORD_LINK` env variable for the api. Inside it, if you place `{token}` string, it will be replaced with the api token which can be send with reset request.

Example:
```bash
AUTH_RESET_PASSWORD_LINK='open-mobile-app://link?token={token}`
```

## Customizing auth link generation
Open `AuthServiceProvider.php` file and locate the following lines. You can edit them to customize the process, but watch out for the `toMailUsing` part as it is not yet documented inside the laravel as of now (08.12.20), and it also NEEDS to generate and return user email verification message, otherwhise it won't be sent.

```php
ResetPassword::createUrlUsing(function ($notifiable, string $token) {
    return str_replace('{token}', $token, config('auth.links.reset'));
});

VerifyEmail::toMailUsing(function ($notifiable, string $verificationUrl) {
    $verificationUrl = str_replace('{verification_url}', $verificationUrl, config('auth.links.reset'));

    return (new MailMessage)
        ->subject(Lang::get('Verify Email Address'))
        ->line(Lang::get('Please click the button below to verify your email address.'))
        ->action(Lang::get('Verify Email Address'), $verificationUrl)
        ->line(Lang::get('If you did not create an account, no further action is required.'));
});
```
