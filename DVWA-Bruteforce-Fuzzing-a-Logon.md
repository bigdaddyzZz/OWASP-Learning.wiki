# Objective
To use a proxy (ZAP) to bruteforce a login page using a fuzzing technique

# Requirements
1. A Target - DVWA (192.168.0.45)
2. An Attacker - OWASP ZAP (localhost:3000)
* To setup ZAP as a proxy [read this page](https://andrewedstrom.com/zap-foxyproxy/) - I changed to port to 3000 
3. [A dictionary of Usernames](https://github.com/danielmiessler/SecLists/blob/master/Usernames/top-usernames-shortlist.txt) - however, we can use the built-in lists in ZAP
4. [A dictionary of Passwords](https://github.com/danielmiessler/SecLists/blob/master/Passwords/Common-Credentials/500-worst-passwords.txt) - however, we can use the built-in lists in ZAP

# Background
### Bruteforce: trying predefined words contained in a wordlist against a username or password
### Fuzzing: Automating the act of sending (usually) random strings to a program to discover how it reacts

The simplistic explanation of what we're about to do is that when you log into a website the username and password can be sent as a string of text to the server in the URL. We are going to capture the request using a string we recognize by sending the request through our proxy, then use the proxy to re-send the login request, but replace the strings in the original request with words from a dictionary file for both the username and the password. If you already had the username, you could omit this step and just fuzz the password. 

# Process
First we need to find the URL being sent to the server that contains the strings we want to replace (Username/Password).
1. Open the DVWA login page. Check that it's been captured in ZAP. If not, your proxy is not running, or configured incorrectly. Yes, I know that the username and password are at the bottom of the page, but that's not the point.
2. Log into the website using the username **THIS_IS_NAME** and the password **THIS_IS_PW**. This login will fail, this is expected.
3. Look at the results from the ZAP Capture. You should have several results of **Method** *GET* and *POST*. A GET request is a incoming transmission from the server, where a POST is a transmission being sent back to the server. In this case, the GET is the server sending the login page to you, and the POST is the login and password you sent back to the server.
4. Click on the post request, you should see the username and Password that you supplied earlier. Double click **THIS_IS_PW** to select it, then right click and choose *Fuzz* from the menu.
5. Select *Payloads* from the new window, Choose *Add*, Type: File Fuzzer, drill down through *fuzz-db > wordlist-user-passwd > generic-listpairs > * click to check the box next to *http-default-pass.txt* then click *Add* and *OK*
6. Double click **THIS_IS_NAME** and repeat the process above, but choose *http-default-users.txt* to add the usernames file.
7. Click the options tab and adjust the *Delay when fuzzing* to 100ms, and check the box to *Follow Redirects*
8. Click *Start Fuzzer*

At this point, the process will take the first name in the list, and try all of the passwords in the password list for it and then repeat for the second name in the list, then the third and so on. This is going to take a minute or thirty depending on network connection, speed of the attack system, rate limiting etc number of usernames and passwords in the respective lists. Go get coffee.

9. When the fuzzer is completed, sort the results at the bottom by the *Size Resp. Body* column heading so that the largest file is at the top. What you should see is that most responses come back with the same size, but there should be at least one result that is a different size, and probably larger. This SHOULD be the successful username and password, note the options in the *Payload* column.

10. Right click the result line and *Open in system browser*, or browse to the site manually. Try logging in with the username and password that was in the *Payload* column.

This is the end of this section, but there's a menu entry for **Brute Force** that requires you to do similar steps, however, when you are setting up the locations for the fuzzer it's a little less obvious, but you can find *THIS_IS_NAME* and *THIS_IS_PW* located in the url, in the same window as before.

***
