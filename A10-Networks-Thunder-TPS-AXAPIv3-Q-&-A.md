**Q. What is AXAPI?**

A. AXAPI is A10 Networks' RESTFul Application Protocol Interface to programmatically interact with A10 Network devices. 

**Q. Why are there version 2 and version 3? Are they backward compatible?** 

A. AXAPIv3 was re-written for ACOS 3.0 and ACOS 4.0. There are a lot of advantages to AXAPIv3, but unfortunately backward compatibility is not one of them. 

**Q. How can I find the version of AXAPI that is on my device?** 

A. Do a 'show version' and look for the line showing AXAPI verison. 

    TH4435-1#sh ver | i aXAPI
          aXAPI version: 3.0
    TH4435-1#



