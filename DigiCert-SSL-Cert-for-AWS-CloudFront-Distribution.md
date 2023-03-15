## How to provision an Entrust Cert for AWS CloudFront Distribution

Since **its-live.jpl.nasa.gov** is a public facing site, we need to have a Public Cert from Entrust. 

### Brand New Certificate
Please follow [JPL Cloud Help instructions](https://wiki.jpl.nasa.gov/pages/viewpage.action?pageId=462543363) on how to create CSR. It links to the [CSR tool](https://webhosting.jpl.nasa.gov/utilities/make_key_cert.html) which makes it very easy.

In order to provision a brand new Entrust Cert, we need to provide the following:

* SSL cert common name: **its-live.jpl.nasa.gov**
* Additional SAN's
  * Skip as this is only needed if there are additional hostnames exist for the **its-live.jpl.nasa.gov**
* UCS Project Number & UCS Task Number for billing purposes
  * Provide Project and Task Numbers for billing
* LDAP Group Name: for cert responsibility and contact purposes
  * If LDAP (mailing) group does not exist, log in to [dir.jpl.nasa.gov](https://dir.jpl.nasa.gov/groups/index.cgi) to create one
  * Currently use newly created **its_live** LDAP group
  * To manage LDAP group (to add/delete members, to change member roles) please use the same [dir.jpl.nasa.gov](https://dir.jpl.nasa.gov/groups/index.cgi) site

**Attention:** Please keep a record of the private key used to generate the certificate request as it will be required in order to upload the certificate (or later renewed certificate) into AWS Certificate Manager (ACM).

### Re-new Existing Certificate
If renewing existing SSL certificate, please login to the [JPL SSL certificates]( https://ssl.jpl.nasa.gov/CertificateRequests/MyCertificates) and renew existing certificate. The same private key, that was used to generate original SSL certificate, is used for renewed certificate, but it won't be required at the time of the renewal. 

We follow the practice of importing renewed certificate as brand new certificate into ACM. This way you can switch back and forth in case there are issues.

Once new SSL certificate is imported into ACM, edit the CloudFormation distribution settings to use the new certificate ([AWS docs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-procedures.html)).

