
1. Will support for Laravel 5.5-5.7 be provided?

Unfortunately, not. Laravel Backup Panel uses the spatie/laravel-backup v6 which [requires](https://docs.spatie.be/laravel-backup/v6/requirements/) PHP 7.2, with the ZIP module and **Laravel 5.8 or higher**. 

Only the spatie/laravel-backup v5 [can work](https://docs.spatie.be/laravel-backup/v5/requirements/) with Laravel 5.5 or higher. But as it is a major version release it will require much more time to support it than to update your project to Laravel 6 (it shouldn't take more than an hour).

Still, if you're sure you can't update and are ready to dedicate your time - feel free to open a PR for Laravel 5 support.