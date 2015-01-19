### Corporate policy says I have to host everything over HTTPS instead of HTTP. Does psmtp support serving the API over HTTPS (only)?
Been there, done that.

The war file's `web.xml` does not enforce a secure connection, but if you're in such an environment then I'm going to assume whatever container your IT/DevOps team is providing to host psmtp is already configured to serve over HTTPS only so you should be fine in that case.

The standalone psmtp app will not run over HTTPS.  Use an Apache httpd reverse proxy instead.  This is actually how I expose my psmtp instance at work.  The test server only exposes Apache over port 443 and I use a reverse proxy to hit anything hosted on Tomcat, including psmtp.  I don't have to worry about providing an SSL connector in the embedded version of the app and corporate IT is happy because the only endpoints into the API are over HTTPS.

### How do I manually send DELETE requests to the API?
Personally, I used Groovy's HttpBuilder and wrote a lightweight client to interact with the API.  A subset of the client is actually available in the psmtp source code under the test folder (I use it for FVT testing of psmtp).  If you're using psmtp as a testing tool, you're going to want to write some kind of REST client to interact with it from your tests.

For quick one offs, curl is a nice tool to quickly and easily fire off any kind of request to the API.  You should be able to find some browser plugins for firefox or chrome to assist you as well.

### Ok, the REST API is nice, but can I not just read the messages stored from my browser?
Not today.  I wrote psmtp to aid in automated application testing.  I write automated tests and so I do all my validation in code.  I have no need to manually inspect the email messages.  But if someone creates a ticket for it and enough people want it then I might be inclined to give it a shot.  I also accept pull requests. :)

### Can I download the attachments only for a given message?
No, not today.  I actually thought about this after I was nearly done coding v0.1.0.  Seems like this would be useful, but I happen not to need it myself at this time so it's on the back burner.  If you want to bring attention to this feature, open a ticket.  This seems like something I may add to the REST API for a v0.2.0 release (no there's no ETA for such a release).