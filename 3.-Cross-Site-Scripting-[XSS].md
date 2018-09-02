Cross-Site Scripting [XSS] is one of the oldest attacks around

Injecting content [usually JavaScript] into server output

Might bring friends: if there is XSS, it's very hard to defend against CSRF [#8 on the list]

**Types of XSS:**

1. DOM-Based [Type 0]: Everything happens on the Client
1. Persistent [Type 1]: Server Stores Malicious input (Worst - Stored in DB)
1. Non-persistent [Type 2]: Server echos back malicious input (Reflective XSS) ie search results where term is malicious such as searching for _<script tags>_ 

**Same origin policy**
* sole protection mechanism for javascript, makes XSS even more dangerous
* JS that is loaded or inline are loaded normally regardless of if it's stored on the server or on a remote source. When the client receives the web page (http://example.com:80/page.php), the security context states that the scripts can access anything from the same source, consisting of matching the  Protocol, Domain and Port, so the script can access cookies that have been sent from the site.

**Protecting against XSS**
### HTML has 5 special Characters
* Angular brackets (< >) delimit Tags
* Double and single quotes (" ') delimit attribute values
* Ampersand (&) for html entities

_You have to escape these characters, This is your blacklist of characters._

### Use Browser Protections
* IE8 introduced XSS protection before anyone else. 
* Now adopted in in all major browsers, except Firefox
* Firefox does not include these protections by default, try application pen testing in FF

### Use Content Security Policy (about 17 mins into video)
* major issue: IE 10/11 doesn't fully support
* server sends header defining where to load content from:
![](https://image.slidesharecdn.com/copyofconference-contentsecuritypolicy-151123223022-lva1-app6892/95/content-security-policy-lessons-learned-at-yahoo-7-638.jpg?cb=1452538028)

* if you have a CSP implemented, you disable inline scripts inherently. 