Live: https://stoyankym.github.io/pawcountants-site/

Google Play:

# Pawcountants website

The landing page and the privacy policy of [Pawcountants](https://github.com/StoyanKYM/pawcountants), in Bulgarian and in English. Plain HTML and CSS: nothing to install and nothing to build. Open `index.html` in a browser to see it.

| File                              | What it is                                                                                                                                                                         |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `index.html`, `en/index.html`     | The landing page. Bulgarian comes first, because the app reads Bulgarian receipts                                                                                                  |
| `privacy.html`, `en/privacy.html` | The privacy policy                                                                                                                                                                 |
| `bg/`                             | Sends old links to the Bulgarian pages, which were there before                                                                                                                    |
| `style.css`                       | The look of all pages                                                                                                                                                              |
| `images/`                         | The mascots, the pictures of the app and of a report with invented expenses, `share.png` and `share-en.png`, which other apps show next to a link, and the QR code for Google Play |
| `fonts/`                          | Nunito and PT Mono, with their licenses                                                                                                                                            |

## Rules

- Change both languages together. The pages in `en/` have the same parts in the same order.
- Load nothing from other websites: no fonts, no analytics, no videos. The privacy policy promises it.
- The line `Content-Security-Policy` in the `<head>` makes the browser refuse every script, and everything that comes from another website. If something new does not show up, look there first.
- When the app starts to send or keep anything new, change the privacy policy first, with a new date.
- The address of the site stands in the `<head>` of all pages, also of the two in `bg/`. If the site moves, replace it there, and in `src/constants/links.ts` of the app.
- The email in the footer and in both privacy policies is also in the app: in `src/constants/links.ts` and in its README. Change it everywhere together.

## When the app is in Google Play

Everything is ready and waits for one word. At the very top of `index.html` and of `en/index.html` change `data-app="soon"` to `data-app="live"`. Then:

- the dashed "Soon on Google Play" becomes a button that opens Google Play,
- the receipt shows a real QR code. On a computer it invites people to scan it, and on a phone to tap it, because nobody can scan their own screen.

Put the address also on the line "Google Play:" at the top of this file and of the README of the app.

Do it only when the page in Google Play opens, or people will land on an error. The address is `https://play.google.com/store/apps/details?id=io.github.stoyankym.pawcountants`, and `images/google-play-code.svg` holds the same one.

Google allows its [official badge](https://play.google.com/intl/en_us/badges/) only for apps that are already there. After that the green button can become the badge: save the Bulgarian and the English one in `images/`, and do not change their colors or proportions.

## Rights

The name, the logo and the mascots are not free to reuse. The fonts are under the SIL Open Font License.
