# Config Component

> Config Component is used to interact with config files

## Usage

You simply call the *get()* function like in the follwoing example.

```php
    Config::getInstance()->get("name", "app");
```

The first function parameter is the config value you want in this case the application name and the seccond parameter is the file it is in. The seccond parameter is primary!