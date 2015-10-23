Installation
------------
The best way to install O2Session is to use [Composer](https://getcomposer.org)
```
composer require o2system/o2session:"dev-master"
```

Initializing a Session
----------------------
Sessions will typically run globally with each page load, so the Session class should either be initialized in your application bootstrap. For the most part the session class will run unattended in the background, so simply initializing the class will cause it to read, create, and update sessions when necessary.

```php
use O2System\Session;

$session = new Session(array(
    'storage' => array(
        'name' => 'session_name',
        'driver' => 'files',
        'save_path' => 'path/to/session/storage',
        'lifetime' => 3600,
        'regenerate_time' => 600,
        'regenerate_id' => FALSE,
        'match_ip' => TRUE
    ),
    'cookie' => array(
        'prefix' => 'cookie_',
        'lifetime' => 7200,
        'domain' => '',
        'path' => '/',
        'secure' => FALSE,
        'httponly' => TRUE
    )
));
```

Retrieving Session Data
-----------------------
Any piece of information from the session array is available through the native php $_SESSION superglobal:
```php
(array) $_SESSION // contains all user session data

// retrieve session item
$_SESSION['item']; // using php $_SESSION superglobal

// retrieve through O2Session class
$session->item;                // using magic getter
$session->userdata('item');    // for backwards compatibility, through userdata() method
```
> Where 'item' is the array key corresponding to the item you wish to fetch. 

For example, to assign a previously stored ‘name’ item to the $name variable, you will do this:
```php
$name = $_SESSION['name'];

// or:

$name = $session->name

// or:

$name = $this->session->userdata('name');
```
> The userdata() method returns NULL if the item you are trying to access does not exist. 

If you want to retrieve all of the existing userdata, you can simply omit the item key (magic getter only works for properties):
```php
$_SESSION

// or:

$this->session->userdata();
```