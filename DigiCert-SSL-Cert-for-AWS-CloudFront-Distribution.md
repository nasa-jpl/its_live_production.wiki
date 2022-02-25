## How to provision an Entrust Cert for AWS CloudFront Distribution

Since **its-live.jpl.nasa.gov** is a public facing site, we need to have a Public Cert from Entrust. 

In order to provision an Entrust Cert, we need to provide the following:

* SSL cert common name: **its-live.jpl.nasa.gov**
* Additional SAN's
  * Skip as this is only needed if there are additional hostnames exist for the **its-live.jpl.nasa.gov**
* UCS Project Number & UCS Task Number for billing purposes
  * Provide Project and Task Numbers for billing
* LDAP Group Name: for cert responsibility and contact purposes
  * If LDAP (mailing) group does not exist, log in to [dir.jpl.nasa.gov](https://dir.jpl.nasa.gov/groups/index.cgi) to create one
  * Currently use newly created **its_live** LDAP group
  * To manage LDAP group (to add/delete members, to change member roles) please use the same [dir.jpl.nasa.gov](https://dir.jpl.nasa.gov/groups/index.cgi) site

If renewing existing SSL certificate, please follow [JPL Cloud Help instructions](https://wiki.jpl.nasa.gov/pages/viewpage.action?pageId=462543363) on how to create CSR. It links to the [CSR tool](https://webhosting.jpl.nasa.gov/utilities/make_key_cert.html) which makes it very easy.