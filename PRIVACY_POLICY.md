# Afield Privacy Policy

**Last updated: December 31, 2026**

Afield is a Mac menu-bar app with a Safari extension. It lets AI agents that you connect use Safari on your Mac. It is made by Alexander Weichart, Osaka, Japan ("I", "me"). I am the controller of the data described here.

**In short:** The app does not collect your data. It has no account, no analytics and no telemetry. Everything it stores stays on your Mac. Page content goes only to the agents you choose to connect, and from there to whatever service runs that agent. I learn who you are only if you buy Afield on this website or write to me.

## How Afield works

Afield runs a small server that listens only on your Mac's loopback address (127.0.0.1). Other computers on your network cannot reach it. An agent can use it only with an access token that you create in Afield. The Safari extension carries the agent's requests to Safari and returns the results to the app.

## What agents can see

When a connected agent asks, Afield reads from the tabs it may use and passes the result to that agent. This can include page text, the page structure, links, form fields, page titles and addresses, and screenshots of a tab. Agents can also click, type and navigate in those tabs.

**This is the purpose of Afield, and it matters for your privacy.** What Afield returns goes to the agent program you connected. Many agents send it on to their provider, for example an AI company's servers, where it is processed under that provider's terms and privacy policy. I do not control those services. Connect only agents you trust, and check their policies.

Afield limits what agents receive:

- Agents work in their own tabs. To use one of your tabs, an agent asks you first, and each use is shown on the page. You can turn asking off in Settings › General.
- Private windows are always off limits.
- A site blocklist, on by default, keeps agents away from banking and payment sites, password managers and Apple account pages. You can edit it, and you can limit each agent to chosen profiles and sites.
- The extension hides the values of passwords, one-time codes, card numbers and similar fields before anything leaves the page. Agents cannot type into those fields; you fill them yourself, for example with AutoFill.
- Afield removes tokens, codes and keys from page addresses it returns.
- Stop, in the menu bar, the Safari toolbar or on the page, halts an agent at once and takes back its tabs. The agent needs your OK to get them back. Removing an agent revokes its access.

## What Afield stores on your Mac

Afield keeps the following in its app container and in your Keychain, on your Mac only:

- **Connected agents:** each agent's name, colour, access settings and when it was last used. Access tokens are stored only as a hash in your Keychain.
- **Settings:** your safeguards, site lists and the names you give your Safari profiles.
- **Agent sessions:** the names agents give their sessions and which tabs they control, so they can continue after a restart. A session is removed after 24 hours without use.
- **Activity log:** the time, agent, action, website host and outcome of each request, kept for 7 days. It does not include page content.

Afield does not save page content, screenshots or form values. Notifications, for example when an agent asks you to sign in, are created on your Mac and do not pass through a server.

Removing an agent deletes its token. Moving Afield to the Trash leaves its data on your Mac. To remove everything, delete Afield's folders in ~/Library/Containers and ~/Library/Group Containers. Keychain items can be removed in Keychain Access.

## The version from this website

### Updates

This version connects to the internet for one thing only: to look for updates, once a day. It asks this website, which passes the request on to GitHub. From there it fetches a small file, and the update itself if there is one to install. It sends no page content and nothing about your agents. As with any request, the servers that deliver it see your IP address and the app's version. You can switch the check off in Settings › About.

### Trial and licence

Afield counts how many calls of the trial are used, and keeps your licence key if you enter one. Both stay on your Mac. The key is checked there, without a connection, and I can't see where or how often it is used.

### When you buy it

Paddle sells this version as reseller and merchant of record. Paddle takes your payment and holds your payment, billing and tax details as a controller of its own, under [Paddle's Privacy Policy](https://www.paddle.com/legal/privacy). I never see your card or bank details.

After a purchase, Paddle tells my licence server about the order. The server keeps:

- your email address and Paddle's customer number
- the order number, what you bought and when
- the licence key it gave you
- a refund or chargeback, if there is one
- the scrambled code of the page you bought on

The server sends the key to your email address. I can also see your order in Paddle's seller account, with the details Paddle shows a seller, such as your name, country and the amount.

To show you the key right after paying, the page for buying makes a random code. It stays in that browser tab until you close it. Paddle and the licence server get only a scrambled form of it with your order. With the code, the page can fetch your key for 30 minutes.

The email with your key has a link that opens Afield with it. The key stands behind the # of that link, so your browser does not send it to this website.

If you lose your key, you can have it sent again to the address of your order. The server uses the address you type only to find the order. It keeps that address for about a minute, until the email is out. To stop misuse, the server also counts requests per address and per IP address for about a day, with a scrambled value instead of the address.

After a refund or chargeback, the number of the key goes into a list of blocked keys that ships with the app. The list holds only numbers, no names and no addresses.

## The version from the Mac App Store

This version opens no connections of its own to the internet. It has no trial and no licence key. Apple handles payment and updates under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/). I receive only the aggregated sales reports Apple provides to developers, not your payment details.

## This website

This website sets no cookies and has no analytics. It loads nothing from other companies, with one exception: when you click Buy on the page for buying, the payment form and its script come from Paddle. Paddle then sees your IP address and may set cookies of its own in that form. Cloudflare hosts this website and sees your IP address in order to deliver the page.

## Email support and public discussions

If you email [afield@weichart.de](mailto:afield@weichart.de), I receive your email address, message, and any attachments you choose to send. Support mail is hosted by Fastmail under [Fastmail's Privacy Policy](https://www.fastmail.com/about/privacy/). I use this information to respond, investigate problems, and keep the context needed for support. I retain it only as reasonably needed for these purposes or legal obligations. Please share only the information needed to explain your request.

If you test Afield through TestFlight, Apple may share the feedback, screenshots and crash reports you choose to send through TestFlight with me, under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

[Afield's GitHub Discussions](https://github.com/AlexW00/afield-community/discussions) are public. Posts, comments, and account information you share there can be seen by others and are processed by GitHub under [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Do not post tokens or private page content. Opening an external link lets that service process ordinary web-request information, such as your IP address, under its policy. Afield does not automatically attach logs or diagnostics to support messages.

## Why, and on what legal basis under the GDPR

- **Order, email address, key:** to deliver your key, send it again and handle refunds. The contract with you, Art. 6(1)(b)
- **IP address on the website and in the update check:** to deliver pages and updates safely. Legitimate interest, Art. 6(1)(f)
- **Request counts when a key is sent again:** to stop misuse. Legitimate interest, Art. 6(1)(f)
- **Support email:** to answer you. The contract with you or legitimate interest, Art. 6(1)(b) and (f)
- **Records the law requires:** accounts and tax. Legal obligation, Art. 6(1)(c)

I don't sell your data, don't use it for advertising and send no newsletter.

## Who receives it

- [Paddle](https://www.paddle.com/legal/privacy): checkout, payment, tax, invoices and refunds, as merchant of record
- [Cloudflare](https://www.cloudflare.com/privacypolicy/): hosts the website, the licence server and its database, and sends the email with your key
- [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement): hosts the app's downloads and updates, and the public discussions
- [Fastmail](https://www.fastmail.com/policies/privacy/): hosts support email

Nobody else, unless the law makes me hand something over.

## How long

- Order, email address and key: for as long as Afield is sold, so that you can always get your key again. Ask me and I'll remove your email address and customer number sooner. Backups lose them within 30 days, and I can't send your key again afterwards. The key and the bare order stay, so that the key is never given to someone else.
- The server's copy of Paddle's messages and of the emails it sent: 30 days.
- The address you type to get a key again: about a minute. Request counts: about a day.
- Support email: for as long as support or the law needs it.

## Where and how safely

I work in Japan. The providers above also process data in other countries, among them the United States. The European Union and the United Kingdom recognise Japan's data protection as adequate. For other transfers the providers rely on the safeguards named in their policies, such as standard contractual clauses.

Connections to this website and to the licence server are encrypted. The licence server holds no payment details, and its logs contain no email address and no key. Only I have access to the server and to the seller account.

## Your choices and rights

You decide which agents to connect, which profiles and sites each may use, and which safeguards are on. You can remove an agent or stop it at any time.

For questions or requests concerning your order, support correspondence or other information I hold, contact me below. Depending on your location, you may have rights to access, correct, delete, restrict, object to, or receive a copy of personal information, and to complain to your local data protection authority. Afield's local data is on your Mac, and I cannot access it. Information processed by agent providers, Apple, Paddle, Cloudflare, Fastmail or GitHub is subject to their own policies.

## Children

Afield does not include advertising or knowingly request children's personal information. Please avoid sending children's personal information in public discussions or support attachments.

## Changes and contact

Updates to this policy will be posted here with a revised date. If a change matters to buyers, I'll say so on this website.

**Alexander Weichart**  
Email: [afield@weichart.de](mailto:afield@weichart.de)
