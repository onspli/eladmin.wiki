# Under the Hood of Eladmin

The main parts of Eladmin are the core class `Eladmin` and base trait `Module\Module`.

## Eladmin class
The core which generates the admin interface and process requests. The simpliest setup is
```php
class MyEladmin extends Eladmin
{
  protected $modules = [ModuleA::class, ModuleB::class];
}
$myeladmin = new MyEladmin;
$myeladmin->run();
```
A module is any class which uses `Module\Module` or some derived trait.

Each module is identified by its `elakey` which is equal to its index in `Eladmin::$modules` array. The `elakey` of Eladmin core is an empty string.

### Requests
```
.
```
Show login page or reditect to first authorized module (if already logged in).

```
?elaasset=<path>
```
Render asset. `path` is relative to `assets` directory

```
?elalogout
```
Logout. Returns `UnathorizedException` if ajax request, or redirect to `.`

```
?elalogin
```
Login. Passing credentials is a scope of authorization module. Redirect to `.` if it isn't ajax request.

```
?elamodule=<elakey>
```
Render webpage with the admin interface of the module.

```
?elamodule=<elakey>&elaaction=<action>&elatoken=<csrftoken>
```
Run an action of the module. Passing values and response format is a scope of the module. Redirect to `.` if it isn't ajax request.

