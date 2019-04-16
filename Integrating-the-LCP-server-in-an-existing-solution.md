Integrating the LCP server in an existing library or distribution platform is quite easy. The frontend platform must be able to:

## Store data resulting from an external encryption

Every incoming publication is encrypted by an external service, for instance the [Encryption Tool](https://github.com/readium/readium-lcp-server/wiki/Encryption-tool) provided as open-source. This external service must use the [Store Method](https://github.com/readium/readium-lcp-server/wiki/License-Server-API#store-the-data-resulting-from-an-external-encryption) of the License Server after processing each file. 

## Generate new licences

Each time a user acquires a publication, the frontend platform must call the License Server to [generate a new license](https://github.com/readium/readium-lcp-server/wiki/License-Server-API#generate-a-license). The frontend platform must pass as payload some user information (level of details chosen by the provider), the user passphrase hint and hash and the rights which will be inserted in the license. It gets a new license in return. The frontend must store the license identifier and its association to the purchase (which is itself associated with a user and a publication) for future use (see below).   
 
## Fetch existing licenses by their identifier 

The client app will request a license by it id (from the link in the status doc) each time it detects that the license has been modified. It can be after a loan extension, a return, a cancellation or a revocation. 

As the LCP server is not accessible from the Web, the provider must put in place in its frontend platform a service which enables fetching an existing license via an https GET method. Such service will request the frontend database, get some information about the user and its passphrase hint and hash (no need to retrieve the rights associated with the license, they have been saved by the License Server. It will then call the Licence Server to [fetch a license by its id](https://github.com/readium/readium-lcp-server/wiki/License-Server-API#fetch-an-existing-license) and will return the license to the caller application.

The (templated) URL to this service must be inserted in the License Status Server configuration, line `lsd/license_link_url`.

## https access to the Status Document Server

The License Status Server is accessible from the Web, therefore the provider has just a requirement to use an https URL for accessing its services.  
