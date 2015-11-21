The idea of HTTP Tarpit is effectively this:  

Layer 1:  
Every time a response generator passes a response with a 200 (OK) code back to the API, the code is randomly changed to something which normal browsers treat the same way as a 200, but which causes (many) scanners issues.

Layer 2:  
A scanner is detected and put on a "bad list". From then on, all responses to that IP will automatically be created by the core server software rather than passed to the API. A random response code will be chosen out of 100, 101, 102, or 401 and no content will be included. These codes, along with no content and a false content-length generally make scanners behave badly: slowing them down, decreasing their accuracy, and even causing them to fail entirely.  

Keep in mind that the Tarpit cannot stop more experienced attackers using custom-made tools. Most script kitties, however, will be baffled.

Other effects when a scanner is detected:  
- ScannerDetected() in the EventHandler class will be called with info pertaining to the attack  
- The console will display a warning with info pertaining to the attack