# Preamble
Improperly securing web apps is a cardinal sin. On of the fundamental tenants of security is to disable or change the default accounts because they are well known. Simply searching for <Software> "default credentials" is all it takes to "hack" a website that has been mis- or un-configured.

# Objective
Testing security using built-in lists of default credentials within OWASP ZAP

# Background
* Target: Security Shepherd (http://192.168.0.47/shepherd/)
* Attacker: Browser, OWASP ZAP

# Process
1. Ensure that ZAP is capturing traffic.
1. Log into Security Shepherd, Click _Lessons_ > _Security Misconfiguration_
1. Enter some dummy credentials in the _User Name_ and _Password_ fields. When you click the _Sign In_ button, you will get an *Authentication Error*.
1. Switch to OWASP ZAP. Select the get request that you just captured.
1. The username and password that you just submitted should be in the middle frame on the right hand side.
1. Highlight the username, right click it and choose _Fuzz_ from the menu
1. Ensure the value in the UserName= is selected. Click the _Payloads_ button, Click _Add_, Select Type: _File Fuzzers_, drill down to: _fuzz-db > wordlist-user-passwd > generic-listpairs_, * click to check the box next to _http-default-users.txt_  Then Click _Add_ > _Add_
1. Highlight the _UserPass=_ value and repeat the process, except, drill down and select _http-default-pass.txt_ instead.
1. Click on the _OPTIONS_ tab and place the Check Mark in the _Follow Redirects_ box
1. Click _Start Fuzzer_ This will try every combination of user names in the http-default-users.txt file and the passwords in the http-default-pass.txt file.
1. When the process is complete, you should find a differently sized _Resp. Body_ field, with a payload of _admin, password_

# Results / Controls
In the Response tab, you should see the Result Key that you can enter for credit on this lesson.

# Anything Further
Unfortunately, Shepherd seems to be mildly broken at this point. The challenge fails to load the required image to pass the appropriate token across in order to hijack the session. If I fix the issue _and_ remember to circle back, I'll update this post.
