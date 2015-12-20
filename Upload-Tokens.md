Upload tokens were created for two reasons:  

1. Normally, all the data in an HTTP packet is kept in memory; this will not work for large uploads.  
2. Some attackers will send huge POST requests slowly in order to tie up ports and slow down the server. In combination with speed limiting, u-tokens can prevent these attacks by denying large POSTs as soon as the header is sent.  

An upload token is essentially a data structure containing a unique fake path, a real path, an expiration time, and a client IP address. When an upload token is constructed, a 32 character string is generated. The fake path will be "/utokens/*random string*". When the correct client sends a POST to that path, the body of the request will be streamed immediately to the real file. This way, much less memory is taken up. Once a u-token is accessed once, or if the expiration time is reached, it is destroyed.  

Don't forget to add the token to the server's registry of u-tokens once you create it. If you want, an upload token can be destroyed before the expiration by calling `Expire()`. It is recommended that you check to see how many u-tokens a client has before issuing another one, else smart attackers could circumvent the protection offered by u-tokens.  

In addition to protecting against slow-post attacks, u-tokens can serve to hide the real location of uploaded files. Not that there's much reason to do so.  

TO DO: example code/tutorial