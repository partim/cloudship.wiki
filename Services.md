This page collects information about services Cloudship could provide.

For each service, it also lists the relevant protocols. These are
separated into *server protocols* for protocols that Cloudship will use to
speak to the outside world, *client protocols* for protocols that
Cloudship will use to communicate to client software of its users, and
*associated protocols* which it uses to collect information from other
services its users may be using.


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

* Server Protocols: SMTP
* Client Protocols: IMAP
* Associated Protocols: IMAP, POP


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

* Server Protocols: XMPP
* Client Protocols: XMPP
* Assoicated Protocols: SIP (primarily for calling), proprietary protocols


## Contact Management

Contact management at its most basic provides the basis for synchronizing
the address books on a user’s various devices. However, in a service that
integrates many forms of communication, there is many opportunities to go
beyond such a basic service.

On the one hand curating a user’s contacts can be improved. Since
Cloudship see most of a user’s communication, it can automatically add
entries, add addresses to entries, etc. Obviously, this needs some care to
make sure automated entries are correct. There may be some rating
reflecting the likelihood that an address is indeed correct. Such rating
can be applied to manually added entries, too, depending on the frequency
of communication with that address and the address’s owner.


* Client Protocols: CardDAV


## Social Network

Social networking currently happens exclusively through walled garden
providers. However, it as become a very important communication tool for
loosely connected groups of people, so it seems to be worthwhile to try to
offer an open, provider-independent alternative.

Social networking services generally provide a user with a means to write
rich-media posts and publish them. Other users can comment on these posts
either in the form of posts of their own or with simple utterances of
their feeling toward the post, known differently as favourites, likes, +1,
or similar.

In order to manage the chaos of all these posts, users are provided with
collections of posts based on a set of other users. Originally really just
a timeline of these posts, most services now try to both filter out
irrelevant posts or mix in additional, relevant posts from people outside
the selected set. These work to varying degrees.

Finally, because posts can be of a rather private nature, visibility can
be limited to certain users.

No standard protocols for such a service exist currently. There are
standard components that such a protocol can be built on, such as Atom
feeds, but some work needs to be done to specify the actual protocol.
Cloudship provides a good vehicle for developing this.


# Data Storage Services

* generic file storage
* specialized storage:
 * photos
 * music
* backup


# Office Services

* calendars
* document sharing and editing

