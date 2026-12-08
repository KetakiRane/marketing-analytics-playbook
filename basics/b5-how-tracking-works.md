# B5. How tracking works

What this answers: how a visit gets a label, how a page records what people do, and how both fail.

## Plain definition

The problem is a sale with no story. Two tools usually carry that story.

UTM tags are labels on a link that show where a visit came from. A usual set is the source (which place), the medium (what kind of message), and the campaign (which effort).

A pixel is a small bit of code on a page. It records what a visitor does, such as a view or a purchase, and sends that record to an ad or analytics tool.

They answer different questions. The tag says which link was used. The pixel says what happened after the click.

## Worked example

This email is made up.

The link looks like this:

`https://shop.example/hats?utm_source=email&utm_medium=newsletter&utm_campaign=spring`

One thousand people click it. The tags say those 1,000 visits came from the spring email.

A pixel on the thank-you page records a purchase. It records 40 purchases.

The shop's own orders show 55 purchases from people who clicked that email. Fifteen purchases never reached the pixel. Some people blocked it. Some closed the page too fast.

If the tag is missing, those visits look like they came from nowhere. If two emails use `Email` and `email`, the report splits one channel into two.

## Common mistakes

- One changed letter in a tag, so one campaign looks like two.
- Trusting the pixel count when many people block it.
- Tagging the ad link and forgetting the email link.
- Keeping only the last tag, so an email that started the visit disappears behind a later search click.

## Sources

- Prior chapter: B4 — The core numbers
- Next chapter: B6 — Credit vs. cause
