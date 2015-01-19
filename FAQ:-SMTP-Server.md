### Corporate policy says only SMTP over SSL servers are allowed.  Does psmtp support this?
Nope, sorry.  It's doable -- the smtp library I use does support it, but I just don't need it at this time.  As always, I gladly accept pull requests.

If you must, start a philosophical discussion with corporate IT.  "Is an SMTP server that doesn't deliver mail really an SMTP server and subject to these suffocating restrictions?"  Something like that should kick off a lively discussion. ;)

Typically you're not going to run psmtp on port 25, though it does respond to connections with a typical "I'm an SMTP server header" so I suspect almost any corporate scanner is going to identify it as an SMTP server so you're probably going to have to have that discussion above. :)

### How about SMTP AUTH, you must support that?
Nope, sorry.  Again, doable, just not on my radar at this time.  Pull requests accepted.

### Attachments, you *must* handle attachments?
Nope, sorry... just kidding!  Yes, attachments are handled via MIME message format.  The psmtp smtp server gladly handles the MIME message format, including attachments.  All attachments are stored and saved with every message.

### What's the limit for attachment size?
There isn't one per se.  You'll know what it is for your deployment when you start seeing `OutOfMemory` exceptions.  Attachments on the order of 10s of MBs should not cause any problems.  With that said, I wouldn't push the boundaries.  This tool is meant to validate an app's sending of email, that's it.  This SMTP server is **not** optimized for speed, concurrency or performance.  You'll especially notice this if you are constantly hammering the SMTP server with multiple messages per second.  The smtp library can probably handle it, the psmtp database code probably will not.  My use case for psmtp is on the order of 30-40 messages per minute (at the most/worst case scenario).  FVT tests do bursts of 5 messages per second, which seems to not bother it, but I wouldn't test that theory over a longer period of time.  This tool is meant to unit and functional testing of apps that send email, it is not designed for load.

### Can you restrict the IPs that can connect to the SMTP server?
Technically it's possible, but it's not something I've implemented.  Again, my use case is that psmtp is deployed in a QA environment where it's just a free for all.  I currently have no need for such a feature so it's not implemented.  Create a pull request or a ticket.

### Can I change the port the SMTP server runs on?
Yes.  Go to the `config.groovy` page on the web app and change the port there. Once you save the settings change, the SMTP server will be restarted on the new port.