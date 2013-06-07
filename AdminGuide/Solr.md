# Solr

CRM allows for custom fields to be defined at both the Ticket level and the
Issue level. Storing additional fields on an ad-hoc basis is a relational
database makes searching for records based on those fields very challenging.

To solve this, CRM indexes all Ticket records in Solr for searching. Solr lets
us save whatever fields are required for each record and still search across all
of the fields. Solr documents do not need to have the same set of fields from
one document to the next.

## Download
Download the 4.2 binary version of Solr from [[http://www.apache.org/dyn/closer.cgi/lucene/solr]].  I usually grab the tarball version.

I have tried using the 4.3 version, but have yet to get Solr 4.3 to run.  It seems they are rewriting a huge chunk of the configuration system for it.  If someone has knows how to get 4.3 up and running, send me an email.

## Installing Solr

Official Solr installation instructions are on the
[[Solr Wiki|http://wiki.apache.org/solr]].

If you are already using Solr for other web applications, or if you are planning
on using it for multiple applications, you might look into setting up
[[Multiple Cores|http://wiki.apache.org/solr/CoreAdmin]] in Solr.

CRM ships with a Solr schema ready to drop into your Solr core's conf directory:
`crm/scripts/solr/schema.xml`.

## Configuration

Once Solr is up and running, you can edit `configuration.inc`
```php
/**
 * Point to the Solr server
 */
define('SOLR_SERVER_HOSTNAME', 'localhost');
define('SOLR_SERVER_PORT', 8080);
define('SOLR_SERVER_PATH', '/solr/crm');
```
