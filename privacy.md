# Privacy Policy

**Last updated: December 31, 2026**

BSIDE is an app for logging the concerts and festivals you go to. This policy explains what
information the app collects, why, who it is shared with, and how you can get rid of it.

We try to ask for as little as possible. Where we could have requested more access and chose not
to, this policy says so explicitly.

If anything here is unclear, email **bsideworkapp@gmail.com**.

---

## Information you give us

**Account information.** To create an account you provide a username, a password, and an email
address or phone number. If you sign up with an email address, the phone number is optional. We do not
ask for your real name, date of birth, or gender. Passwords are handled by our authentication provider (Supabase) and are stored
as salted hashes; we never see or store your plain-text password.

**Phone number (optional if you use an email address).** You can add your number when you sign up or
later. We use it to let you sign in with it, and to help people who already have your number in their
contacts find you on BSIDE. Your number is not shown on your profile. However, someone who has it and
uses contact matching can see which BSIDE account it belongs to, and people who searched for it before
may be notified when you join.

**Contacts (optional).** If you tap **Find Contacts** and allow access, the app reads the phone numbers
in your contacts to look for people already on BSIDE. It does not use your contacts' names, emails, or
other details.

- Each number is turned into a scrambled code (a SHA-256 hash) on your phone, and only the codes are
  sent to our server. A hash hides the number from casual view, but it is not anonymous: someone with
  access to it could work out the number.
- We save the codes with your account, including those for people who are not on BSIDE, so we can tell
  you if one of them joins later.
- They are deleted when you delete your account. To have them, or your phone number, removed sooner,
  email **bsideworkapp@gmail.com**. Turning off access in iOS Settings stops future matching but does
  not delete codes already saved.

**Profile information.** Optionally: a display name, a short bio, and a profile picture.

**Content you create.** The shows you log and everything attached to them — your rating, liner
notes, best song, the date and venue, any lists or superlatives you build, and the other BSIDE
users you tag as having been there with you.

**Photos.** If you add a profile picture or attach photos to a logged show, those images are
uploaded to our storage provider.

- BSIDE does **not** request access to your photo library. When you pick an image, iOS shows you
  its own picker and hands us only the specific images you chose — the app never receives, and
  cannot browse, the rest of your library.
- The app asks for camera permission only if you choose "Take Photo" for a profile picture.
- Before any image is uploaded it is re-encoded, which **strips embedded metadata** including the
  GPS coordinates, device model, and timestamp that cameras normally write into photo files.

**Search text.** When you log a show by typing a sentence like "Phoebe Bridgers at the Greek in
2022," that sentence is processed to pull out the artist, venue, city, and date. See
**AI-assisted search** below.

**Social connections.** Who you follow and who follows you.

## Information collected automatically

**Approximate location (optional).** If you grant location permission, BSIDE requests your location
at **reduced accuracy**. This is not a promise about how we handle a precise coordinate — it means
the app is built so that iOS never gives it one. The system deliberately fuzzes your position
before the app ever sees it, and iOS will show your location as approximate rather than precise.

We use it to show concerts happening near you and to identify your city. Before your coordinates
are sent onward to Ticketmaster, we round them further, to roughly a one-kilometer grid. We do not
store a history of your locations, and we do not request or use background location — the app can
only see where you are while you are using it. The app works without this permission; you simply
won't see the "near you" features.

**Basic technical data.** Our hosting provider records standard server logs (IP address, timestamp,
request path) as part of operating the service.

**What we deliberately do not collect.** BSIDE contains no analytics SDK, no advertising SDK, and
no third-party tracking or attribution libraries of any kind. We do not use the Advertising
Identifier, we do not ask for App Tracking Transparency permission, and we never request access to
your calendar, microphone, health data, or music library.

## AI-assisted search

When you log a show by typing a sentence, that sentence is sent to our server, which forwards **the
sentence text only** to OpenRouter, an AI routing service, which passes it to the underlying model
provider (currently OpenAI). The model's only job is to pull structured details — artist, venue,
city, date — out of your sentence so we can find the right show.

- Your identity is **not** forwarded to OpenRouter. Your app is signed in to our server as usual,
  so we know which account made the request, but what we pass onward is the sentence and nothing
  else: no username, no email, no account ID, no device identifier.
- We do not store the sentence in our database. The extracted details are used to search for a
  matching show and are then discarded.
- Once the sentence reaches OpenRouter and the model provider, their own retention and logging
  practices apply. See [OpenRouter's privacy policy](https://openrouter.ai/privacy).
- The feature is optional. You can skip it entirely by using the manual entry option or ordinary
  search, and nothing is sent anywhere.

Please avoid typing anything into that box you would not want processed by an outside AI service.

## Spotify (optional)

If you choose to connect Spotify, you are sent to Spotify to authorize the connection. BSIDE
requests a **single permission: read your top artists** (`user-top-read`). We do not request access
to your listening history, your saved library, your playlists, or playback control, and we cannot
post anything to your account.

The import is **one-time**. We exchange the authorization for a short-lived token, read your top
artists, and then discard the token. BSIDE stores no Spotify credentials of any kind — no password,
no access token, no refresh token — so we have no standing ability to read your Spotify account.
Refreshing your top artists requires you to authorize again.

From that import we keep **only your top artists** — artist names, Spotify artist IDs, artist
images, and genres — to display your "top rotation" on your profile and to help you find people
with similar taste. We also count top-artist data across all users in aggregate to show which
artists are popular on BSIDE; this is counted in bulk and is not presented as "this specific person
listens to X."

You can disconnect Spotify at any time from your profile, which deletes the stored artists, and
revoke BSIDE's access directly at
[spotify.com/account/apps](https://www.spotify.com/account/apps).

## Gmail (optional)

If you choose to connect Gmail, BSIDE searches your mailbox for concert ticket emails so you can log
past shows without entering each one by hand. Nothing in your Gmail is accessed unless you tap
**Connect Gmail** and approve it on Google's own sign-in page. We never see your Google password.

**The permission.** BSIDE requests one Gmail permission: read-only access (`gmail.readonly`). Google
does not offer a "ticket emails only" version, so its consent screen describes access to your whole
mailbox. BSIDE cannot send, change, or delete your email.

**What we read.** Each time you run an import, our server searches for order and ticket emails that
appear to come from Ticketmaster, AXS, DICE, Eventbrite, SeatGeek, StubHub, Live Nation, and Gametime.
For up to 100 matching emails, we retrieve the **sender, subject line, date, and the short preview
snippet** Gmail generates. We do not retrieve full message bodies or attachments. Because this is a
search, some results may not be concerts, such as a sports ticket or a ticket seller's newsletter.

**How AI is used.** The sender, subject, date, and snippet of those emails are sent to OpenRouter,
which passes them to an AI model (currently an OpenAI model, run by OpenAI or Microsoft Azure) to pick
out the artist, venue, city, and event date. We instruct OpenRouter to use only providers that do not
train AI models on this data. We do not add your BSIDE username, email address, or account ID.
However, a subject line or snippet can itself contain personal details, such as your name or an order
number, and we do not remove those first. By connecting Gmail and running an import, you are asking us
to share this information for that purpose.

**What we keep.**

- We do not save the emails, subject lines, or snippets to our database.
- The concerts we find are shown to you to review. Nothing is added to your profile until you log it.
  Once you do, it is treated like any other log, including being visible to other people.
- If a concert we find is missing from BSIDE's shared catalogue, we add the artist, venue, and date to
  it, even if you don't log the show. That entry does not say who it came from, and it stays if you
  later delete your account.
- If something goes wrong during an import, our server's error logs may include concert details taken
  from your emails, such as an artist, venue, and date.
- We use Google's temporary access token to run the import, and do not save it on your phone or in our
  database. We do not check your Gmail in the background.

**Disconnecting.** Google may keep BSIDE listed as a connected app after an import. You can remove its
access at any time at [myaccount.google.com/connections](https://myaccount.google.com/connections).
You can delete imported shows like any other log. To ask us to delete anything else that came from
your Gmail, email **bsideworkapp@gmail.com**.

**Our commitments for Google data.** BSIDE's use and transfer of information received from Google APIs
will adhere to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements. In particular, we use Gmail data only to provide the import
feature you asked for. We do not sell it, use it for advertising, or use it to train AI models. No
person at BSIDE reads it unless you give us permission for specific messages, it is needed for
security, or the law requires it.

## Setlist.fm import (optional)

If you choose to import from Setlist.fm, you type in your Setlist.fm username. Our server sends that
**username** to Setlist.fm to get the list of shows you have marked as attended there. We do not ask
for your Setlist.fm password, and we do not send Setlist.fm your BSIDE username or email address.

We do not save your Setlist.fm username to our database. The shows we find are listed for you to
review, and nothing is added to your profile until you log it. If a show is missing from BSIDE's
shared catalogue, we add its artist, venue, and date, without saying who it came from.

## What we do NOT do

- We do **not** sell your personal information.
- We do **not** share your information with advertisers, and the app contains no ads.
- We do **not** use third-party analytics, advertising, or tracking SDKs.
- We do **not** track you across other apps or websites.
- We do **not** use your content to train AI models.

## What other people can see

BSIDE is a social app, so some information is visible to others by design:

- Your username, display name, bio, profile picture, and profile statistics.
- The shows you log, your ratings, your written notes, your lists, and your superlatives.
- Who you follow and who follows you.
- If you tag another user as having attended a show with you, that user and people viewing that
  log can see the tag.

**Please treat everything you post as public.** BSIDE does not currently offer a private-profile
mode; if we add one, we will update this policy.

**Our public website.** Shows you log and rate can also appear on
[bsideapp.org](https://bsideapp.org/shows), which anyone can visit without an account and which search
engines can list. A log there can show the artist, venue, date, your rating, and your best song. It can
also show your written note, but only after we have reviewed and approved it. We do not publish your
username, name, or profile picture there: each log is credited to "A Bside fan," with a number showing
which of that person's logs it is. Someone who knows which shows you went to might still recognize
yours. If you delete a log, it is removed the next time the website is updated, although search engines
may keep a copy for longer. To have a log taken off the website while keeping it in the app, email
**bsideworkapp@gmail.com**.

**Images are publicly accessible.** Profile pictures and concert photos are stored in public
storage buckets, which means anyone with the direct image URL can open it. Do not upload images you
would not be comfortable being publicly accessible.

## Who we share information with

We use a small number of service providers to run the app. They process data on our behalf:

| Provider | What they receive | Why |
|---|---|---|
| **Supabase** | Account credentials, phone number, scrambled contact numbers, profile, logs, photos | Hosting, authentication, database, file storage |
| **OpenRouter** (and the model provider it routes to, currently **OpenAI**) | The text of a search sentence, with no identifying information | Extracting artist / venue / date from what you typed |
| **OpenRouter** (and the model provider it routes to, currently **OpenAI** or **Microsoft Azure**) | Sender, subject, date, and preview snippet of matching ticket emails | Only if you connect Gmail: finding the concerts in them |
| **Google** | An authorization request and searches of your Gmail | Only if you connect Gmail |
| **Spotify** | A one-time authorization request | Only if you connect Spotify |
| **Setlist.fm** | The Setlist.fm username you type in | Only if you import from Setlist.fm |
| **Ticketmaster** | Coordinates rounded to roughly a one-kilometer grid | To return concerts near you |
| **Apple** | Purchase and download data | App Store distribution |

Our catalogue of artists, venues, and past shows is compiled in advance from public music
databases such as Setlist.fm and MusicBrainz. That happens on our own servers, before you ever
search — your searches are not sent to those services. The one exception is the optional Setlist.fm
import described above, which sends them the username you enter.

We may also disclose information if required by law, or to protect the rights, safety, or property
of BSIDE or its users.

## Data retention and deletion

We keep your information for as long as your account exists.

You can delete your account at any time from **Profile → Settings → Delete Account**. Deleting your
account removes your profile, your phone number, your saved contact codes, your logs, your lists, and
your Spotify top artists. It also deletes the profile pictures and concert photos you uploaded from our
storage. Cached copies of an image may stay reachable for a short time afterward.

Older versions of the app may not delete your uploaded photos. Please update BSIDE before deleting your
account, or email **bsideworkapp@gmail.com** and we will delete them for you.

Some content may remain briefly in backups before being overwritten. Aggregated statistics that cannot
identify you may be retained. A backup we made during a security update in December 2026 may still hold
some phone numbers. Email us if you want us to check for yours and delete it.

## Security

Data is transmitted over encrypted connections (HTTPS/TLS). Your login tokens are stored in the iOS
Keychain rather than ordinary app storage. Data is stored with our hosting provider using access
rules that restrict rows to their owner, and third-party API keys are held server-side rather than
inside the app. No system is perfectly secure, and we cannot guarantee absolute security, but we
work to protect your information using industry-standard measures.

## Children

BSIDE is not directed at children under 13, and we do not knowingly collect personal information
from children under 13. If you believe a child has provided us with personal information, contact
us and we will delete it.

## Your rights

Depending on where you live, you may have the right to access, correct, export, or delete your
personal information, and to object to or restrict certain processing. Most of this is available
directly in the app — you can edit your profile, edit or delete individual logs, disconnect
Spotify, and delete your account. For anything else, email us at **bsideworkapp@gmail.com** and we
will respond within 30 days.

If you are in the EEA or UK, our legal bases for processing are: performing our contract with you
(operating your account), your consent (location, contacts, Spotify, Gmail, Setlist.fm, camera), and our legitimate interests
(keeping the service secure and functional).

California residents: we do not sell or share personal information as those terms are defined by
the CCPA/CPRA.

## International users

BSIDE is operated from the United States and our service providers store data in the United States.
If you use the app from elsewhere, your information will be transferred to and processed in the
United States.

## Changes to this policy

If we make material changes to this policy, we will update the date at the top and, where
appropriate, notify you in the app. Continued use of BSIDE after a change means you accept the
updated policy.

## Contact

Questions, requests, or complaints: **bsideworkapp@gmail.com**
