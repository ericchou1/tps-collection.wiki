##A10 Networks Thunder TPS AXAPIv3 Q & A

**Q. What is AXAPI?**

A. AXAPI is A10 Networks' RESTFul Application Protocol Interface to programmatically interact with A10 Network devices. 

**Q. Why are there version 2 and version 3? Are they backward compatible?** 

A. AXAPIv3 was re-written for ACOS 3.0 and ACOS 4.0. There are a lot of advantages to AXAPIv3, but unfortunately backward compatibility is not one of them. This Q&A is only applicable to AXAPIv3. 

**Q. How can I find the version of AXAPI that is on my device?** 

A. Do a 'show version' and look for the line showing AXAPI verison. 

    TH4435-1#sh ver | i aXAPI
          aXAPI version: 3.0
    TH4435-1#

**Q. Where can I find examples of using AXAPIv3 with Thunder TPS?**

A. We have a number of standalone [script examples](https://github.com/a10networks/tps-scripts) and [collections](https://github.com/a10networks/tps-collection) that includes supplementary files. 

**Q. Where would you recommend I start?**

A. Depends on your preference, some common examples include [using curl](https://github.com/a10networks/tps-scripts/blob/master/axapi_curl_example.txt), [Node.js](https://github.com/a10networks/tps-scripts/blob/master/axapi_example.js), and [Python](https://github.com/a10networks/tps-scripts/blob/master/axapi_example.py).

**Q. Those examples are great, but how about examples in other languages, such as Go, PowerShell, and ____?**

A. If there is something you'd like to see but not there, please submit an [issue](https://github.com/a10networks/tps-scripts/issues),

**Q. But I need it now in Go, PowerShell, and ____! Comm'on!**

A. Please see the section below on how you can help. :)

**Q. How can I help?**

A. We are glad you asked, we are happy to take your Pull Request. 

**Q. How can I integrate TPS using AXAPIv3 with my project?**

A. You can take a look at our [FastNetMon](https://github.com/pavel-odintsov/fastnetmon/tree/master/src/a10_plugin) integration. 





