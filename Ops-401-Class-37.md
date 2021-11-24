# Introducing ZAP
Zed Attack Proxy (ZAP) is a free, open-source penetration testing tool being maintained under the umbrella of the Open Web Application Security Project (OWASP). ZAP is designed specifically for testing web applications and is both flexible and extensible.

At its core, ZAP is what is known as a “man-in-the-middle proxy.” It stands between the tester’s browser and the web application so that it can intercept and inspect messages sent between browser and web application, modify the contents if needed, and then forward those packets on to the destination. It can be used as a stand-alone application, and as a daemon process.

![ZAP without Proxy](https://www.zaproxy.org/getting-started/images/browser-no-proxy.png)

If there is another network proxy already in use, as in many corporate environments, ZAP can be configured to connect to that proxy.

![ZAP with proxy](https://www.zaproxy.org/getting-started/images/browser-network-proxy.png)


ZAP provides functionality for a range of skill levels – from developers, to testers new to security testing, to security testing specialists. ZAP has versions for each major OS and Docker, so you are not tied to a single OS. Additional functionality is freely available from a variety of add-ons in the ZAP Marketplace, accessible from within the ZAP client.

Because ZAP is open-source, the source code can be examined to see exactly how the functionality is implemented. Anyone can volunteer to work on ZAP, fix bugs, add features, create pull requests to pull fixes into the project, and author add-ons to support specialized situations.

<br>

all content cited from [zapoxy.org](https://www.zaproxy.org/getting-started/)

***

This content pertains to our studies this week as we explore app sec and analysis techniques & tools utilized in app sec.