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
Module is any class which uses `Module\Module` or some derived trait.