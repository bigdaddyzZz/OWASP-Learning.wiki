In my reading, I was made aware of a project by OWASP to provide intentionally Broken Web Apps ([OWASP BRoken Web Apps](http://www.owaspbwa.org/)) for learning purposes. Poking around in the offerings, I found *Security Shepherd* which is similar to DVWA but with more offerings. So I'm taking a quick look through and making notes along the way.

# Objective
To use a fuzzing technique to access hidden information.

# Requirements
A Target - Security Shepherd (http://192.168.0.47/shepherd)
An Attacker - Kali Linux OWASP ZAP (localhost:3000)


# Background
Taken from the Insecure Direct Object Reference lesson page:

`Insecure Direct Object References occur when an application references an object by it's actual ID or name. This object that is referenced directly is used to generate a web page. If the application does not verify that the user is allowed to reference this object, then the object is insecurely referenced. `

# Process
1. Ensure ZAP is capturing requests and visit the lesson page. Select the **Refresh your Profile** button
2. Switch to OWASP ZAP and select the POST request from the history tab in the bottom frame.
3. In the middle right frame, if you have _Request_ tab selected, you should see that the _username_ variable is available and the current value is _guest_
4. Highlight (select) guest, right click and choose _Fuzz_ from the menu.
5. Click _Payloads_, Click _Add_, and choose a payload. You could fill in any number of usernames you wanted to here, but for the sake of brevity you can choose _Type: File Fuzzers > Fuzzdb > wordlist-user-passwd > generic-listpairs_ and check the box beside http-generic-users.txt and click _Add > Ok_ and _Start Fuzzer_
6. When the process is finished, you can sort the results by _Size Resp Body_ column in the lower frame and look for the abnormally high message, in this case, it's the _username: admin_ request. Select the message, ensure you've selected the _Response_ tab in the top right frame and you should see that the Result Key was returned.

`Result Key: 2NHwpdEVEh9s7sUBXgMYluJNOrcXPqB+8DKfEflkX0RMiTbA6kRG+uJFbYz4QkyNi9yAg+EAQcqP0eI2SdSfaQ==`

7. You can copy this result key into the *Submit Result Key* field at the top of the Lesson page in the browser.

For more fun, try the challenges in Security Shepherd.

In Challenge 1, the process is the same except instead of selecting the username of guest, the username is being referenced by an integer instead. Instead of using the http-generic-users.txt file fuzzer, use _Type: String_ (the default) and put the numbers 1 through 20 on individual lines and run the fuzzer.

Challenge 2 can be completed in the same way as Challenge 1, except that instead of using integers, it uses the md5 values of the integers. I used Excel to generate a series of numbers from 0 to 125 (yeah, I know there's more programmatic ways of doing it), then copied and pasted into [an online MD5 Hash generator](http://www.miraclesalad.com/webtools/md5.php) to generate the hash values for those numbers. Then copied and pasted the hashes into the string list, and saved the string list in ZAP for future use.
