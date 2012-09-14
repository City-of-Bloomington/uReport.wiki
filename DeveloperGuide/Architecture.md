# System Architecture
uReport is, ultimately, just another server-side web application with a MySQL
database.


# [[Front Controller]] (index.php)
* Parse the URL of the request
* Create an empty Template
* Check access control
* Load the Controller
* call the Action on the Controller, passing in the Template
* render the Template that comes back

# [[Controllers]]
* have actions that populate the Templates

# [[Templates]]
* are Views and ViewLayout combined
* have output format

# [[Models]]
* ActiveRecord style
* Lists are collections of ActiveRecord objects