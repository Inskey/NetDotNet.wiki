1. To provide a flexible, close-to-the-core yet powerful API for dynamic content generation  
  i. Manipulation of all aspects of the HTTP Response packet  
  ii. Build web pages in an object-oriented style by treating tags as objects and reusing components/code
  iii. Powerful tools for generating content at a high level
2. To allow for customization at all levels  
  i. Change automatic response pages (e.g. 404) to your liking, even making them dynamic
  ii. Choose to load files into memory or have them streamed from the filesystem on request  
  iii. See detailed information and have access to powerful commands in the console
3. To have security from the ground up, eliminating the need for a conglomeration of add-ons and workarounds  
  i. Choose to limit connections per IP  
  ii. Customize the automatic Request Timeout to prevent Tor's Hammer and Slowloris attacks  
  iii. Built-in optional "HTTP Tarpit" - slows down vulnerability scans or makes them inaccurate  
  iv. All code is in C# (or VB) rather than an interpreted language such as PhP  

A note on security: While NetDotNet is designed to resist attacks and scans, it is still the developer's responsibility to build secure web pages and reliable code.