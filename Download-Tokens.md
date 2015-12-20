Some attackers will attempt to take down your site by rapidly requesting huge files. It is recommended that any large files are added to the `protected-pages` list in server.properties, thus requiring a download token to access.  

Like upload tokens, download tokens will, when created, associate a randomly generated path with an IP and a real path. To allow a client to download a protected file, simply direct them to the path generated when the `DownloadToken` object is constructed (which will be "/dtokens/*random string*"). Once the page has been accessed, the d-token will be deleted. D-tokens can also be deleted through the API or they can be set to expire at a certain time.  

In addition to stopping big-download attacks, d-tokens can be used to obscure the real location of sensitive resources. That said, d-tokens should never be used for authorization. Any files that require logging in to fetch should be put behind a dynamic generator that checks authenticity and returns the file in the result body. If you have a resource that should require both authentication and a d-token, use the following pattern:  

1. Have the referring page generate a d-token pointing to another dynamic page which contains the resource  
2. Have that dynamic page check that the client is authorized, and give back the file in the result body  

TO DO: example code/tutorial