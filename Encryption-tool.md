The goal of this cross-platform command-line executable is to be usable in any processing pipeline. 

Note that several processes can be active in parallel if necessary.

Name: __lcpencrypt__

## Accepted source formats

The encryption tool currently supports:

- EPUB 2
- EPUB 3 (with embedded multimedia content, media overlays, etc.)
- PDF
- Readium Packages, i.e. Readium Web Publications ([specification](https://readium.org/webpub-manifest/)) archived using the Readium Packaging Format ([specification](https://readium.org/webpub-manifest/packaging.html)). This includes Audiobooks ([specification](https://readium.org/webpub-manifest/profiles/audiobook.html)), PDF files embedded in Readium Packages, Digital visual Narratives ([specification](https://readium.org/webpub-manifest/profiles/divina.html)) and (X)HTML-based Publications ([specification](https://readium.org/webpub-manifest/profiles/epub.html)).
- W3C Audiobooks ([specification](https://www.w3.org/TR/audiobooks/)) packaged as LPF files (([specification](https://www.w3.org/TR/lpf/)))

## Recommended Use

The encryption tool stores the encrypted file in its target storage location and notifies the license server of the URL of this new encrypted publication. The user must provide both a storage location and its corresponding public URL.

### Parameters:

* __-input__: file path of the source file. The utility can load files from a file system or an HTTP(S) server (it will use a GET request).
* __-storage__: target location for the encrypted publication, without filename. It is either an S3 bucket or the path to a file system from which files are accessible via HTTP(s). See the details below on its format. 
* __-url__: base url associated with the storage. This must be a public URL.
* __-contentid__: optional, unique identifier of the encrypted publication. If omitted, a uuid is generated.
* __-filename__:optional, file name of the encrypted publication; if omitted, contentid is used as a file name.
* __-temp__: optional, working folder for temporary files.
* __-lcpsv__: optional, host name of the License Server to be notified; syntax http://username:password@example.com.
* __-notify__: optional, URL, notification endpoint of a CMS; syntax http://username:password@example.com.
* __-verbose__: optional, boolean, the information sent to the LCP Server and CMS will be displayed.

### S3-related parameters:

* __-s3-endpoint__: optional, custom S3 endpoint for S3-compatible storage providers (e.g. Cloudflare R2, MinIO, Backblaze B2).
* __-s3-force-path-style__: optional, boolean, use path-style S3 URLs (bucket in path instead of subdomain); often required by S3-compatible providers.
* __-s3-disable-ssl__: optional, boolean, disable SSL when talking to the S3 endpoint; intended for local/dev S3-compatible servers.

### Format of the __storage__ parameter and the corresponding __url__ parameter

If encrypted publications are stored in Amazon S3 buckets, the requested syntax is "s3:" + the AWS region (e.g., "eu-west-3") + ":" + the S3 bucket name (e.g. "lcp-storage"). Example: "s3:eu-west-3:lcp-storage". 

If encrypted publications are stored in a file system (e.g., a network drive), the syntax depends on the OS on which the Encryption Tool is installed. On MacOS, it could be something like "/Volumes/my.org/www/lcp-storage".

The __url__ value must correspond to the chosen storage value. For instance, let's imagine that _storage_ corresponds to a folder in a network drive, e.g., "/Volumes/my.org/www/lcp-storage" on a Mac, and that files stored in this network drive are accessible from the Web at "http://my.org/lcp-storage/*". __url__ must therefore be set to "http://my.org/lcp-storage".

If you are using Amazon S3 buckets to store encrypted publications, and you are using something like "s3:eu-west-3:lcp-storage" as a storage value, the __url__ value will be like "https://lcp-storage.s3.eu-west-3.amazonaws.com" (please read S3 documentation for more details). 

The Encryption Tool will send the value of the __url__ parameter, appended to the file name of the encrypted publication, to the License Server. This URL will then be inserted into each license generated for this publication and used by reading systems to fetch the encrypted publication.  


### Processing

__The encryption tool will:__

* Load the source file, exits on error if the file is not found or is not parsable.
* If the content identifier is not set, generate a unique publication identifier.
* Generate a content encryption key.
* Encrypt the source content, exits on error if the process aborts.
* Upload the protected file to the target location, exits on error if the process aborts.  
* Optionally, send a notification to the license server.

__The license server will:__

* Store the unique identifier and the URL of the encrypted file in its database.
* Use this information to populate the licenses it generates.
* Not be able to [return an encrypted publication](https://github.com/readium/readium-lcp-server/wiki/LCP-License-Server-API#fetch-an-encrypted-publication) or [generate a licensed publication](https://github.com/readium/readium-lcp-server/wiki/LCP-License-Server-API#generate-a-licensed-publication), as it does not manage the stored publication.

## Legacy Use

The encryption tool stores the encrypted file in a temporary storage location and notifies the LCP license server of this new encrypted publication. The license server moves the encrypted file to its final storage location, which is static and set by configuration. 

### Parameters:

* __-input__: file path of the source file. The utility can load files from a file system or an HTTP(s) server (uses GET).
* __-output__: temporary location of the encrypted publication. This is a directory path, without a filename. This path must be directly accessible from the license server (i.e. it must be on a shared network drive). If not set, the encrypted publication will be temporarily created into the current directory. 
* __-contentid__: optional, unique identifier of the encrypted publication. If omitted, a uuid is generated.
* __-temp__: optional, working folder for temporary files.
* __-lcpsv__: optional, http endpoint of the license server (lcpserver), used for notifying that new content is available.
* __-login__: required if -lcpsv is used; login used to connect to the license server.
* __-password__: required if -lcpsv is used; password used to connect to the license server.

### Processing

__The encryption tool will:__

* Load the source file, exits on error if the file is not found or is not parsable.
* If the content identifier is not set, generate a unique publication identifier.
* Generate a content encryption key.
* Encrypt the source content, exits on error if the process aborts.
* Upload the protected file to the output directory, exits on error if the process aborts.  
* Optionally, send a notification to the license server.

__The license server will:__

* Move the encrypted file to its target storage location (as per its configuration).
* Store the unique identifier and the name of the encrypted file in its database.
* Use this information and the static configuration of the target URL of the publication to populate the licenses it generates.
* Be able to [return an encrypted publication](https://github.com/readium/readium-lcp-server/wiki/LCP-License-Server-API#fetch-an-encrypted-publication) and [generate a licensed publication](https://github.com/readium/readium-lcp-server/wiki/LCP-License-Server-API#generate-a-licensed-publication).

## Format of the JSON payload sent to the license server

The encryption tool is using PUT on <lcpsv>/content/<content-id> with a json structure as payload:
 
The json struct contains:

* content-id: content identifier.
* content-encryption-key: content encryption key.
* storage-mode: indication of the way the encrypted content is stored: 0 = not stored yet; 1 = stored on S3; 2 = stored in a file system.  
* protected-content-location: absolute URL (cf recommended use) or temporary file path (cf legacy use) of the encrypted publication.
* protected-content-disposition: original file name.
* protected-content-type: media type of the encrypted content.
* protected-content-length: size of the encrypted content.
* protected-content-sha256: hash of the encrypted content.

See[ the corresponding License Server API method](https://github.com/readium/readium-lcp-server/wiki/License-Server-API#store-the-data-resulting-from-an-external-encryption)

## Samples of use

` lcpencrypt -input "~/epubfiles/epub31.epub" -storage "/Users/X/lcp/files/storage" -url "https://edrlab.org/pub/storage/" -lcpsv "http://192.168.0.1:8989" -login "login" -password "password" `

` lcpencrypt -input "~/epubfiles/epub31.epub" -storage "s3:eu-west-3:lcp-storage" -url "https://lcp-storage.s3.eu-west-3.amazonaws.com" `

` lcpencrypt -input "~/epubfiles/epub31.epub" -contentid epub31 -output "~/readiumlcp/encfiles/" `

## Implementation notes

Communication between the utility and the LCP server is currently protected only by HTTPS. 
