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

    TH3030-2#sh ver | i aXAPI
          aXAPI version: 2.1
    TH3030-2#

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

**Q. How can I find out the endpoints and body of the API calls I want to make?**

A. If you have an A10 device and the configuration you want, the quickest way is to do a 'show json-config' with optional parameters at the end. 

    TH4435-1#show json-config system

    a10-url:/axapi/v3/system
    {
      "system": {
        "anomaly-log":1,
        "attack":1,
        "attack-log":1,
        "ddos-attack":1,
        "ddos-log":1,
      }
    }
    TH4435-1#

If you do not have an A10 device, we are happy to help you out. Please contact your accounts team or A10 support. 

**Q. What if I require really deep integration using AXAPIv3 and calling support and/or A10 is not a good solution?**

A. Well, we want to say thank you first, and please contact us for the first time and we will provide you with our schema file that makes up the AXAPI calls (version 3 only). 










