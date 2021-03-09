## How to provision an Entrust Cert for AWS CloudFront Distribution

Since **its-live.jpl.nasa.gov** is a public facing site, we need to have a Public Cert from Entrust. 

In order to provision an Entrust Cert, we need to provide the following:

* SSL cert common name: **its-live.jpl.nasa.gov**
* Additional SAN's? (Your site currently doesn't use any SAN's)
* UCS Project Number & UCS Task Number for billing purposes
* LDAP Group Name: (for cert responsibility and contact purposes)