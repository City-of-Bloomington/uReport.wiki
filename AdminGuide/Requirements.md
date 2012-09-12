# Requirements

## Web Server

CRM will work with a web server capable of running PHP. Accommodation
will need to be made to support the Open311 interface, which normally is
implmented using Apache's mod_rewrite.

### [[Apache|http://httpd.apache.org]] (recommended)

#### SSL
For security it is highly recommended to host the entire application over
SSL. PHP sessions are tracked using cookies, which if intercepted, are just as
good as a user's password. Hosting over SSL minimizes this risk.

#### mod_rewrite
The Open311 interface is implemented relying on Apache's mod_rewrite to
route requests to the correct PHP script.

## [[PHP|http://php.net]] >= 5.3

This application relies on code features only found in PHP 5.3 and greater. In
addition there are particulay PHP libraries that we rely on. Make sure these are
available in your PHP install.

#### XML
This extension is enabled by default in most PHP installations.

#### Curl
Web service and error reporting calls are implemented using curl functions.

#### LDAP
We support integrating with LDAP or ADS directories for user information
and, if desired, authentication.

#### Solr
This is a PECL extension. You'll need to install it by doing:
```bash
pecl install solr
```
Full documentation is in the [[PHP manual|http://us.php.net/manual/en/book.solr.php]].

### General Configuration Notes

PHP needs the following ini settings that might differ from the default `php.ini`

* register_globals: off
    - With PHP 5.3 this should be the default, but some hosts have it enabled.
* error_reporting:
    - CRM is written to work with no errors with error_reporting set to
      `E_ALL | E_STRICT`.
* arg_separator:
    - To do valid XHTML strict, hrefs cannot be written with plain
      &. Rather than using entities, we chose to use the W3C recommendation of using
      the semicolon in all markup. PHP can use both semicolon and ampersand when
      parsing url parameters.
        + arg_separator.output = ";"
        + arg_separator.input = ";&"
* Date
    - Be sure to edit the date settings for your location. CRM deals
      with location-based reports and uses these values when mapping.
        + date.timezone
        + date.default_latitude
        + date.default_longitude

## [[MySQL|http://dev.mysql.com]] (or an equivalent, such as [[MariaDB|http://mariadb.org]])

There are several drop-in replacements for MySQL.

## Third Party Libraries

### [[Zend Framework|http://framework.zend.com]]
CRM uses a few features from the ZendFramework. You will need to download the
ZendFramework and put it somewhere accessible by Apache.  In `configuration.inc`,
you'll set the path to wherever you put it.

### [[YUI 3|https://yuilibrary.com]]
The javascript for CRM relies on the YUI library. Most production installs
depend on external hosting for YUI, either from Yahoo or Google. However, if you
want, you can download YUI and host it yourself. In `configuration.inc`,
point to whatever host you're using for YUI.

## External Web Services (required)
### [[Solr|http://lucene.apache.org/solr]]

The search interface is written to use Solr. You will need to install a Solr
server somewhere accessible to this web application. In `configuration.inc`,
point to wherever you installed Solr.

## External Web Services (optional)

As a city, there's a lot of information that's useful for the reports that
resides in other applications. Currently supported are GIS Addressing and Rental
applications. The applications that provide this information are going to vary
from city to city. CRM is written to expect custom XML data from webservices of
applications that provide this information. Setting up the webservice interfaces
to these applications will propably require custom code.

### [[CAS|http://www.jasig.org/cas]] (Single Sign on)

For improved security, all City of Bloomington web applications are configured
to use CAS for authentication. This way, passwords never need to be stored in
individual web applications and users only ever type their passwords into one
website. If you have your own CAS server, you can configure CRM to do CAS
authentication.

You will need to download the phpCAS library from
[[https://wiki.jasig.org/display/CASC/phpCAS]].

CAS authentication can be disabled by leaving it undefined in `configuration.inc`

### Master Address

CRM can use a Master Address system for reverse geolocation and address
validation. Talking to a MasterAddress webservice is handled entirely in
`classes/AddressService.php`. You will need to adapt the functions in this class
to match your own addressing server.

MasterAdress lookups can be disabled by leaving `ADDRESS_SERVICE` undefined in
`configuration.inc`

### Rental

CRM will attempt to look up owner information for rental properties. Currently,
it is hard coded to work with the City of Bloomington's Rental application. A
more customizable interface is coming in a future release. However, the only
block that attempts to query Rental is `locations/locationInfo.inc`. By manually
editing this block in all of it's formats, you should be able to adapt it for
your own situation.

Rental lookups can be disabled by leaving `RENTAL_SERVICE` undefined in
`configuration.inc`

### [[Skidder|http://code.google.com/p/skidder]] (External Error Logging)

In the City of Bloomington, we have a central web service, called Skidder, that
all web applications report and errors to. Skidder collects the errors, reports
them to developers, and provides for browsing, slicing, and dicing the error
reports. Direct notification to developers when errors occur is the best way to
make sure bugs are fixed quickly.

Skidder is open source and available at [[http://code.google.com/p/skidder]]

Skidder reporting can be left undefined in `configuration.inc`, if not not desired.
