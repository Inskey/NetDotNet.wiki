1. To provide a flexible, close-to-the-core yet powerful API for dynamic content generation  
  - Manipulation of all aspects of the HTTP Response packet  
  - Build web pages in an object-oriented style by treating tags as objects and reusing components/code
  - Powerful tools for generating content at a high level
2. To allow for customization at all levels  
  - Change automatic response pages (e.g. 404) to your liking, even making them dynamic
  - Choose to load files into memory or have them streamed from the filesystem on request  
  - See detailed information and have access to powerful commands in the console
3. To have security from the ground up, eliminating the need for a conglomeration of add-ons and workarounds  
  - Choose to limit connections per IP  
  - Customize the automatic Request Timeout to prevent Tor's Hammer and Slowloris attacks  
  - Built-in optional [HTTP Tarpit](https://github.com/Inskey/NetDotNet/wiki/HTTP-Tarpit) - slows down vulnerability scans or makes them inaccurate  
  - All code is in C# (or VB) rather than an interpreted language such as PhP  

A note on security: While NetDotNet is designed to resist attacks and scans, it is still the developer's responsibility to build secure web pages and reliable code.