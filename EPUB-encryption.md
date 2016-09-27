In order to prepare encrypted files, you will simply have to:

- check access to the source folder, where unprotected EPUB files are stored (e.g. ~/epubfiles)
- create a target folder for encrypted files (e.g. ~/readiumlcp/encfiles)
- move to $GOPATH (cd $GOPATH)
- execute lcpencrypt from the bin subfolder:

Example: 
`> bin/lcpencrypt -input "~/epubfiles/epub31.epub" -contentid epub31 -output "~/readiumlcp/encfiles/epub31.lcp.epub" `