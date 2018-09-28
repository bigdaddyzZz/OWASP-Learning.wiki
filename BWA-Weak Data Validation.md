# Preamble
According to the Web Application Hackers Handbook, the fundamental problem with applications is that all user input is untrusted. Because we ask users to put values into an application, the users are the arbiter of what gets entered and we have no control over what is entered.

Data validation is a method used to ensure that values entered by the end user are expected and to limit the entered data to valid information. For example, when a user enters a phone number into a field, there's no need to allow them to enter an alpha character if the characters should be all digits.

# Objective
We will be attempting to bypass the built-in data validation in a web form to illustrate its weakness, and find a better solution.

# Background
* Target: OWASP Security Shepherd (192.168.0.47/Shepherd)
* Attacker: OWASP ZAP, Browser

# Process
1. Ensure ZAP is capturing requests and login into Security Shepherd
1. Click Lessons > Poor Data validation
1. Enter a number into the field. Submitting a positive value returns a message "Valid Number Submitted". Submitting a negative number returns a message "An Error Occurred: Invalid Number: Number must be greater than 0"
1. Switch to OWASP ZAP, and take a look at the POST request that was just captured. In the _userdata=_ you'll see the number that was submitted. because the second request (negative number) didn't pass the _client side_ validation, it was never actually sent to the server.
1. Right click the POST request and select _Open/Resend with Request Editor_
1. On the REQUEST tab, change the positive number to a negative number, then click the _Send_ button to send the new request.

# Results / Controls
On the Response tab, you should get a message confirming the successful submission of a negative number anad the Key to submit in the lesson.

`<h2 class='title'>Validation Bypassed</h2><p>You defeated the lesson validation. Result Key: <a>CfTwgEvdz0YI0IiJKGlOw/YiUvEEFhc/Ij+8Ln1nIhKelBJgDH5oNfcU2dwsSOt5Q3Xl9sthC0igwJ0cx35KcRMifR7ieal0lIiUjTCFA0GmQZCHFV7lZ9B5SVi9IFKypekJTVKzhyHTqOqv2IfGug==</a></p>`

# Anything Further
Challenge 1 is fairly straightforward, When you submit your order for memes, can you make the total bill equal $0? What about if you order 1 Troll, and -200 "notbad" memes?

Challenge 2 Has to do with Boundary Issues, specifically not rejecting data that exceeds defined ranges. For example, who would ever need -1 Trolls? Entering this value gives a total of $0 but because the data is validated and rejected, it's a non-successful check. What about if you had a need for 99999999 trolls? That's way too many. Where would you store them?
