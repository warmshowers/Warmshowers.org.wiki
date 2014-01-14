We use Mandrill for mailhandling, both incoming and outgoing. See Randy for the credentials (we only have one set of credentials).

### Incoming Mail

Incoming mail is super-critical and a fundamental mission of the site. Most member communications now goes through this route, and that means that if this breaks, things are in really bad shape. There have been times that a large incoming email (with a huge attachment) has blocked the incoming mails. At one point, and perhaps still, a single failed hit on our incoming webservice could block all mail until it was resolved.

Incoming mail going to messages@reply.warmshowers.org (the reply-to on all email from the site) gets routed via SMTP to Mandrill, and Mandrill then shoots us a hit on the service at https://www.warmshowers.org/services/rest/mandrill_events with the full details about the message. (The Mandrill admin links for this are https://mandrillapp.com/inbound/routes?domain=reply.warmshowers.org and current events can be viewed at https://mandrillapp.com/settings/webhooks/batches?id=3). The mandrill_incoming module is configured at https://www.warmshowers.org/admin/build/services/mandrill_incoming, but I doubt you'd need to change it.

If you get an alert about Mandrill not being able to get through to the webhook, you can visit 

* The [events link](https://mandrillapp.com/settings/webhooks/batches?id=3) to see what the problem is; the options are to retry, stop trying, etc.
* The Warmshowers [admin/reports/dblog](https://www.warmshowers.org/admin/reports/dblog) (choose mandrill_incoming and perhaps other).

Note that Nagios monitoring is also set up for incoming mail, and after 2 hours of no mail received, there will be an email alert from Nagios.

Successful incoming email automatically gets transformed into a private message on the site, and that automatically results in a notification to the recipient.

#### Mandrill "[MANDRILL FAILED]" incoming

Incoming messages to the Mandrill webhook need to meet a number of criteria. They have to have a valid hash, have to be from a user that has privileges to post a message, and have to have a valid message to reply to. If any of these items fail, a notification is sent to an admin. Most of the time it's just an invitation to Linkedin or something stupid like that ("Ralph Schmage has invited you to check out Dropbox [MANDRILL FAILED]" or "I've lost all my money and I'm stuck in Manilla [MANDRILL FAILED]"). But on occasion a member has mangled an email somehow, and it has to be manually put together and sent on, as with "Mail clients that can't do reply-to etc." below.

#### Mail clients that can't do reply-to or that also mangle the subject

Email from the site has a reply-to address composed of the hash and @reply.warmshowers.org, like "messages+mid.342659.1.eMCkb8MrYClHd4nq0LhGpE8HHXB=@reply.warmshowers.org". It also includes the mid..hash at the end of the subject line.

The vast majority of our mail is correctly handled by people's email client doing a reply-to to the special messages... email reply, and then the to: address is used for routing.

A few people have email clients that don't respect the reply-to header; those emails land in the wsl@warmshowers.org account. There is a filter rule on the randy@warmshowers.org account which looks at the *subject* (which also has the routing hash) and if it finds the mid+routing hash there, it forwards it on to messages@reply.warmshowers.org. This all seems to work most of the time. There are a few cases where they reply-all and this results in two posts in private messaging.

Then there are just a few people with email clients which don't respect reply-to AND break the subject header in half, losing the routing hash. This happens ever couple of days, and when it does I copy the body into an email, copy the routing hash into the subject, and send the whole thing to messages@reply.warmshowers.org. That just solves it. 

### Outgoing Mail

Outgoing mail is super easy - The site just gives outgoing mail to postfix locally, which is set up to send all mail to Mandrill using SMTP. 

The great thing about Mandrill is that it gives us delivery reports about every single email, so it's really easy to debug what's going on with a particular user (at least to the point of delivery to their provider... no way to find out why it went into spam folder, etc.)

If you log into http://mandrillapp.com you get a dashboard which allows you to search with a number of searches. If you just put an email into the search box that's usually good enough.

On occasion, a user will mark mail as spam. I just visit the [Rejection blacklist](https://mandrillapp.com/settings/rejections) (Gear Icon->Rejection Blacklist) and make sure that anything that is on the rejection list because marked as spam is removed. 

If a user *was* bouncing but the bounce is resolved, you might need to also remove them from the rejection blacklist. This is unusual though. Most bouncers never recover.
