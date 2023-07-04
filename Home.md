# Google Login 
## Improving security
Implementing Google login in a Laravel app allows users to sign in to the application using their Google credentials. This feature offers convenience for users who may already have Google accounts and eliminates the need for them to create new login credentials specifically for your app. Also it allows users to not have to remember their password, and maybe forget it. Furthermore, Google login uses the OAuth 2.0 protocol which provides a secure token-based authentication, to protect user data. 

## Why Google Login
After users authenticate with Google, you can access certain user information with their consent. This data can be used to enhance their experience within the application.

## Implementation
1. First of all, we have to create a new project in the Google Cloud Platform (GCP) and follow the first 4 steps from this website: https://techsolutionstuff.com/post/laravel-8-socialite-login-with-google-account.

![image](https://github.com/Ignacio-amat/security_assignment/assets/112752484/63c41acc-0224-49f0-94e4-9922118384df)

2. Next, we have to add the composer package to the project, so we use the command, `composer require laravel/socialite`.

3. Then, in the `config/services`, we are going to add the following code snippet. For the client id and secret, you have to add the ones that were created from the first step.

![image](https://github.com/Ignacio-amat/security_assignment/assets/112752484/45d85923-0c3a-4f27-bb60-eb454f0ebb4b)

4. We are also going to create a new migration called, add_google_id_in_users_table, with the following code:

![image](https://github.com/Ignacio-amat/security_assignment/assets/112752484/447acd92-f82b-4839-8681-90e99c4ead12)

5. Next, in the `config/app`, we are going to add the SocialiteServiceProvider to the providers array, and the Socialite class to the aliases array. 

6. After that, we will create the `Google Controller` to put in our methods, as follows:

![image](https://github.com/Ignacio-amat/security_assignment/assets/112752484/ca3accb2-431b-44f7-856d-a999967cd59c)

7. Later, we add the routes to the `web.php`:

![image](https://github.com/Ignacio-amat/security_assignment/assets/112752484/ea4bceb1-840e-4ac8-96f3-cba6f673a102)

8. Finally, we add a button to the `login.blade.php` like so:

![image](https://github.com/Ignacio-amat/security_assignment/assets/112752484/8cefa6e7-1f9e-439b-827a-67e84abe268e)

#### There it is, Google login should now be working.
##### I followed this tutorial video at the end of the page: https://dev.to/techtoolindia/how-to-login-with-google-in-laravel-8-2d1i