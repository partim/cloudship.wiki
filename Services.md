This page collects information about services Cloudship could provide.

# Communication Services


## Email

Email is still the foundation of all communication on the Internet,
however unloved and flawed. Cloudship will provide incoming and outgoing
email service for the Cloudship's domains and, optionally, through
accounts with other mail services.

Incoming email can be filtered and directed either to local mail accounts
or forwarded to other addresses. Filtering rules include the result of
spam detection performed on each email. Simple default rules are available
and should cover pretty much all cases.

Each user has exactly one mail account. Each mail account has infinitely
many mail boxes. All stored email is being indexed and searchable,
including, as far as possible, the attachments. This index is available
also in the account-wide search function. To support search, messages can
be tagged (Tags could be a cross-service thing: everything can be tagged
and when searching, these are presented specially. This thing is kind of
common now with hashtags being so popular. Might even use that syntax.). 

Email is being encrypted and decrypted transparently. Cloudship creates
(or can import) PGP and S/MIME keys and certificates for accounts and
mail addresses. It can search and import the public keys and
certificates of correspondents. Incoming messages are being decrypted
and signatures checked. Outgoing messages are encrypted if public keys
for all recipients are known and have been enabled for encryption (there
may be an autoencrypt feature: if a key is known or can be found in a
reliable place [DANE?]), messages will be encrypted without any user
intervention). Thus, messages are stored locally in plain text for
further processing.

Accounts on other services ("associated mail accounts") can be
integrated seamlessly. Messages from these accounts are fetched
regularly and inserted into the local system like any other message. If
any of the addresses for this account is used in outgoing mail, the
message is routed through that service. Transparent encryption can be
used for these services as well.

Protocols: SMTP, IMAP, POP (as client for associated accounts)


## Instant Messaging

Originally a service featuring near-instant delivery of short messages and
indication of user’s current availability status, these messages have
transformed with the arrival of the always-on mobile age. 

Unfortunately, over the time a venerable zoo of protocols and services has
emerged in the sector. As with email, Cloudship provides messaging
services for its own domains. It natively uses the XMPP protocol.
Additionally, it can act as a gateway for accounts on other services using
various protocols.

Because of the latter feature, Cloudship will act as a client for most of
these protocols. It may also act as a client for federated XMPP services
in order to improve multi-device handling and provide transparent
off-the-record encryption. Some research needs to be done how feasible
XMPP as a server-to-client protocol is in this case or whether it may be
easier to come up with something new.

Much like email, Cloudship can retain the chat protocols and make them
searchable.


## Contact Management

Management of a user’s contacts is an important feature, for the users
themselves but also as a foundation for improving other services.  For
instance, whether a user repeatedly has been communicating with someone is
a good indicator for rating email messages.


## Social Network

* provide a timeline of posts
 * accessible publicly or only for certain people
 * other people can comment or like or whatnot
* curate a news feed from other people’s timelines and other sources
* technically: Atom feeds with access control slapped on
 * needs identity (see contact management above)
 * probably a good idea to provide cloud caching for the timeline


# Data Storage Services

* generic file storage
* specialized storage:
 * photos
 * music
* backup


# Office Services

* calendars
* document sharing and editing

