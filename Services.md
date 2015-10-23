This page collects services Cloudship could provide.

* **Email** – provide incoming and outgoing email service for the
  Cloudship's domains and, optionally, through accounts with other
  mail services.

  Incoming email can be filtered and directed either to local mail
  accounts or forwarded to other addresses. Filtering rules include
  the result of spam detection performed on each email. Simple default
  rules are available and should cover pretty much all cases.
  
  Each user has exactly one mail account. Each mail account has infinitely
  many mail boxes. All stored email is being indexed and searchable,
  including, as far as possible, the attachments. This index is available
  also in the account-wide search function. To support search, messages can
  be tagged (Tags could be a cross-service thing: everything can be tagged
  and when searching, these are presented specially. This thing is kind of
  common now with hashtags being so popular. Might even use that syntax.). 

  Email is being encrypted and decrypted transparently. Cloudship creates
  (or can import) PGP and S/MIME keys and certificates for accounts and
  mail addresses. It can search and import the public keys and certificates
  of correspondents. Incoming messages are being decrypted and signatures
  checked. Outgoing messages are encrypted if public keys for all recipients
  are known and have been enabled for encryption (there may be an autoencrypt
  feature: if a key is known or can be found in a reliable place [DANE?]),
  messages will be encrypted without any user intervention). Thus, messages
  are stored locally in plain text for further processing.

  Accounts on other services ("associated mail accounts") can be integrated
  seamlessly. Messages from
  these accounts are fetched regularly and inserted into the local system
  like any other message. If any of the addresses for this account is used
  in outgoing mail, the message is routed through that service. Transparent
  encryption can be used for these services as well.

  Protocols: SMTP, IMAP, POP (as client for associated accounts)


* **Messaging**

  Blubblubb