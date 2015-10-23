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
> $session will be used as an example variable at this documentation page.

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

Adding Session Data
-------------------
Let’s say a particular user logs into your site. Once authenticated, you could add their username and e-mail address to the session, making that data globally available to you without having to run a database query when you need it.

You can simply assign data to the $_SESSION array, as with any other variable. Or as a property of $session.

Alternatively, the old method of assigning it as “userdata” is also available. That however passing an array containing your new data to the set_userdata() method:

```php
$new_data = array(
    'username' => 'o2system',
    'email' => 'user@o2system.in,
    'is_logged_in' => TRUE
);

$session->set_userdata($new_data);
```
> Where $new_data is an associative array containing your new data.


If you want to add userdata one value at a time, set_userdata() also supports this syntax:
```php
$session->set_userdata('some_name', 'some_value');
```

If you want to verify that a session value exists, simply check with isset():
```php
// returns FALSE if the 'some_name' item doesn't exist or is NULL,
// TRUE otherwise:
isset($_SESSION['some_name'])

// Or you can call has_userdata():
$session->has_userdata('some_name');
```