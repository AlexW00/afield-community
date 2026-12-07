# Afield Privacy Policy

**Last updated: December 7, 2026**

Afield is a Mac menu-bar app with a Safari extension. It lets AI agents that you connect use Safari on your Mac. It is developed by Alexander Weichart ("I", "me").

**In short:** Afield does not collect your data. It has no account, no analytics, no telemetry and no server of mine. Everything Afield stores stays on your Mac. Page content goes only to the agents you choose to connect, and from there to whatever service runs that agent.

## How Afield works

Afield runs a small server that listens only on your Mac's loopback address (127.0.0.1). Other computers on your network cannot reach it. An agent can use it only with an access token that you create in Afield. The Safari extension carries the agent's requests to Safari and returns the results to the app. Afield itself does not connect to the internet.

## What agents can see

When a connected agent asks, Afield reads from the tabs it may use and passes the result to that agent. This can include page text, the page structure, links, form fields, page titles and addresses, and screenshots of a tab. Agents can also click, type and navigate in those tabs.

**This is the purpose of Afield, and it matters for your privacy.** What Afield returns goes to the agent program you connected. Many agents send it on to their provider, for example an AI company's servers, where it is processed under that provider's terms and privacy policy. I do not control those services. Connect only agents you trust, and check their policies.

Afield limits what agents receive:

- Agents work in their own tabs. By default they can also use your tabs, and each use is shown on the page. You can require your approval for each of your tabs in Settings.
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

## Purchases

Afield is sold through the Mac App Store. Apple handles payment under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/). I receive only the aggregated sales reports Apple provides to developers, not your payment details.

## Email support and public discussions

If you email [afield@weichart.de](mailto:afield@weichart.de), I receive your email address, message, and any attachments you choose to send. Support mail is hosted by Fastmail under [Fastmail's Privacy Policy](https://www.fastmail.com/about/privacy/). I use this information to respond, investigate problems, and keep the context needed for support. I retain it only as reasonably needed for these purposes or legal obligations. Please share only the information needed to explain your request.

If you test Afield through TestFlight, Apple may share the feedback, screenshots and crash reports you choose to send through TestFlight with me, under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

[Afield's GitHub Discussions](https://github.com/AlexW00/afield-community/discussions) are public. Posts, comments, and account information you share there can be seen by others and are processed by GitHub under [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Do not post tokens or private page content. Opening an external link lets that service process ordinary web-request information, such as your IP address, under its policy. Afield does not automatically attach logs or diagnostics to support messages.

## Your choices and rights

You decide which agents to connect, which profiles and sites each may use, and which safeguards are on. You can remove an agent or stop it at any time.

For questions or requests concerning support correspondence or information I hold, contact me below. Depending on your location, you may have rights to access, correct, delete, restrict, object to, or receive a copy of personal information, and to complain to your local data protection authority. Afield's local data is on your Mac, and I cannot access it. Information processed by agent providers, Apple, Fastmail or GitHub is subject to their own policies.

## Children

Afield does not include advertising or knowingly request children's personal information. Please avoid sending children's personal information in public discussions or support attachments.

## Changes and contact

Updates to this policy will be posted here with a revised date.

**Alexander Weichart**  
Email: [afield@weichart.de](mailto:afield@weichart.de)
