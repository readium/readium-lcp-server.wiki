Integrating the LCP server in an existing distribution platform is quite easy, but some mistakes are easy to do and need to give some recommandations:

## Enable storing data resulting from encryption in the License Server

Every incoming publication is encrypted by a service external to the License Server, for instance the [Encryption Tool](https://github.com/readium/readium-lcp-server/wiki/Encryption-tool) provided as open-source.   

This external service must use the [Store Method](https://github.com/readium/readium-lcp-server/wiki/LCP-License-Server-API#store-the-data-resulting-from-an-external-encryption) of the License Server after encrypting each file, so that the License Server can then generate licenses for this content. 

If the "test frontend server" is installed, you can alternatively [Post a non-encrypted publication](https://github.com/readium/readium-lcp-server/wiki/Test-Frontend-API#post-a-publication-to-the-server)  to this server: the publication will be automatically encrypted and the License Server notified immediately. The "test frontend server" is used in this case as an encryption middleware.

## Connect your distribution platform to the license server 

Your distribution platform must at least integrate four methods of the LCP server API: 

### Generate a new license

Each time a user acquires a publication, your distribution platform must call the License Server to [generate a new license](https://github.com/readium/readium-lcp-server/wiki/LCP-License-Server-API#generate-a-license). The distribution platform must pass as a payload some user information (the level of details is chosen by the provider), the user passphrase hint and hash plus the rights which will be inserted in the license. The distribution platform gets a new license in return. 

The distribution platform must then store the license identifier and associate it with the user purchase for future use.

The database of your distribution platform must therefore have a structure similar to this: 

![CMS database structure, transaction, user, publication](https://edrlab.org/public/img/LCP-CMS-database.png)

### Fetch a fresh license

The client app will request an existing license by it id (from the link in the status doc) each time it detects that the license has been modified. It can be after a loan extension, a return, a cancellation or a revocation. 

As the License Server is not accessible from the Web, the provider must put in place in its distribution platform a "proxy" service which enables fetching an existing license via an HTTPS (!) GET method. Let's call it a **License Fetcher**. 

Such service will request the database of the distribution platform, get some information about the user and its passphrase hint and hash (no need to retrieve the rights associated with the license, they have been saved by the License Server). It will then call the Licence Server to [fetch a license by its id](https://github.com/readium/readium-lcp-server/wiki/LCP-License-Server-API#fetch-an-existing-license) and will return the license to the caller application.

The (templated) URL to this service must be inserted in the License Status Server configuration, line `lsd/license_link_url`.

Those using the Test Frontend Server will find that [this server provides such a service](https://github.com/readium/readium-lcp-server/wiki/Test-Frontend-API#fetch-an-existing-license). 

### Check overshared licenses

A backend system developed by the provider will retrieve from the License Status Server the [list of all licences which seem overshared](https://github.com/readium/readium-lcp-server/wiki/LCP-Status-Server-API#list-licenses-statuses-with-a-filter). The provider can choose how many devices must be registered to a license for an item to be returned. This paginated list is contains a license id, a status, a device count. Using this information, the provider can decide to revoke or not these licenses.

### Revoke a license

A backend system developed by the provider will revoke a license by calling the [revocation service](https://github.com/readium/readium-lcp-server/wiki/LCP-Status-Server-API#revokecancel-a-license) of the License Status Server. A revoked license cannot be un-revoked. 

## Use HTTPS to access to the Status Document Server and the License Fetcher

The License Status Server and the License Fetcher are accessible from the Web, therefore, for security reasons, each provider has a requirement to use HTTPS URLs for accessing their services. This is part of the [Content Conformance section](https://readium.org/lcp-specs/releases/lsd/latest#21-content-conformance) in the Readium License Status Document specification. 

To setup HTTPS, you may consider using an NGINX reverse-proxy. There are many how-to for this free software, and its configuration is quite easy. If you're not using TCP port 80 for the Status Document Server, a proper configuration of the reverse-proxy will enable you to show to the Web clean URLs with no TCP port indication.   
 
## Consider caching encrypted EPUB files

EPUB or PDF files are encrypted once and exposed on the Web, so that reading applications can easily download them. They can be exposed on the Web because they are AES-256 encrypted; without the proper key, they cannot be open. 

If your distribution platform is successful, these files will be downloaded hundreds of time and they can be large. Therefore you may decide to use some caching mechanism to optimise HTTP downloads. It can be a Varnish, it can be a Cloud CDN, that's your call. But customers may thank you for that.  

## Think carefully before activating the retrieval of Licensed Publications

The optimum process is to let an LCP compliant reading application fetch a license and do what is necessary to download the encrypted content exposed on a Web server somewhere. If you are a bookseller or public library, this is possible if you give users an access to a personal OPDS feed full of LCP licenses. An application capable of processing these licenses will then offer a wonderful experience to its user, who will only have to select a title, select "install" (or "import", "download" ...), wait until it's done, read. 

But what if you can only offer from your website a link to each publication the user has acquired, ready for download on a desktop computer or mobile device? A basic solution is to enable the download of `.lcpl` licenses, and ask users to import these small files into an LCP compliant reading application. This is what Adobe has proposed for years with `.acsm`. The downside is that many users will not know what to do with such files and you'll have to document that they can be imported in any LCP compliant reading app (no "ADE" involved). 

An alternative solution is to prepare a Licensed Publication **server side** by embedding the license inside the encrypted EPUB file. Then give the user access to this `.epub` file, ready for download. The advantage is that users will know that this `.epub` file _is_ the ebook they are expecting. The downside is that you will loose the efficiency of the cache you may have applied to all encrypted EPUB files; that your server will have to do some I/O-intensive processing; that some users will try to open this .epub in e.g. iBooks, which will refuse it.

So there is no "best" solution, LCP is very flexible and you'll have to choose the solution that fits your needs.  

## Give access to a helper page

Users will forget their passphrase. Whatever passphrase is chosen and whatever hint is displayed, some users will need a way to get their passphrase back. But as it is personal information, you as a provider should not store this passphrase in clear: you will store instead the passphrase *hash* in your distribution platform, so that it can request licenses to the License Server.

This is why the URL of a helper page should be present in each license. This link is indicated in the License Server configuration via the property `license/links/hint`. The corresponding resource should be an html page which gives advice on how to change the passphrase. After such change, the status document will indicate that the license has been updated and, if the user is online, he will be able to open his publications with the new passphrase. 

## Option: manage renew requests using your own rules

By default, if the `renew` parameter of the `license_status` section of the configuration is set ([details here](https://github.com/readium/readium-lcp-server#license_status-section)), License Status documents embed a renew link which references the License Status Server via [its standard API method](https://github.com/readium/readium-lcp-server/wiki/LCP-Status-Server-API#process-a-lending-renewal). This is a templated url: the client can provide an end date-time, and it should provide a client id and name.

The License Status Server accepts renew request if they do not exceed the value of the `renew_days` parameter of the same section of the configuration. 

A provider may prefer to handle renew requests using its own rules, e.g. disallow a loan extension if there is a waiting queue or if the ebook is recent. This is the reason why the configuration provides two optional parameters: 

- If `renew_page_url` is set, "renew" links in the status document will take this value, which references an html page of the distribution platform of the provider. Human interactions are expected (like filling a form). These interactions should ultimately result in an updated License Status or a failure message. 
- If `renew_custom_url` is set, "renew" links in the status document will take this value, which references a REST endpoint on the distribution platform of the provider; the provider will return an updated License Status or a failure message.

In both cases, 
- if the rules setup by the provider conclude in a failure, the provider must send back to the client an error consisting of an http code specified in the LSD specification (400 if the request is erroneous, 403 if the renewal period is incorrect, 404 if the license was not found, 5xx in case of an internal server error) and a Problem Details JSON object as defined in [[RFC7807](https://readium.org/lcp-specs/releases/lsd/latest#normative-references)].
- if the rules setup by the provider conclude in a possible loan extension, the provider must call the License Status Server via [its standard API method](https://github.com/readium/readium-lcp-server/wiki/LCP-Status-Server-API#process-a-lending-renewal), including the expected query string parameters, and forward back to the client its return message. 


  



 
