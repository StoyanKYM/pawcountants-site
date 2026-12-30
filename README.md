Live: https://stoyankym.github.io/pawcountants-site/

Google Play: 

# Pawcountants website

The landing page and the privacy policy of [Pawcountants](https://github.com/StoyanKYM/pawcountants), in Bulgarian and in English. Plain HTML and CSS: nothing to install and nothing to build. Open `index.html` in a browser to see it.

| File                              | What it is                                                                                                                                            |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `index.html`, `en/index.html`     | The landing page. Bulgarian comes first, because the app reads Bulgarian receipts                                                                     |
| `privacy.html`, `en/privacy.html` | The privacy policy                                                                                                                                    |
| `bg/`                             | Sends old links to the Bulgarian pages, which were there before                                                                                       |
| `style.css`                       | The look of all pages                                                                                                                                 |
| `images/`                         | The mascots, the pictures of the app and of a report with invented expenses, and `share.png` and `share-en.png`, which other apps show next to a link |
| `fonts/`                          | Nunito and PT Mono, with their licenses                                                                                                               |

## Rules

- Change both languages together. The pages in `en/` have the same parts in the same order.
- Load nothing from other websites: no fonts, no analytics, no videos. The privacy policy promises it.
- The line `Content-Security-Policy` in the `<head>` makes the browser refuse every script, and everything that comes from another website. If something new does not show up, look there first.
- When the app starts to send or keep anything new, change the privacy policy first, with a new date.
- The address of the site stands in the `<head>` of all pages, also of the two in `bg/`. If the site moves, replace it there, and in `src/constants/links.ts` of the app.
- The email in the footer and in both privacy policies is also in the app: in `src/constants/links.ts` and in its README. Change it everywhere together.

## When there is an APK

The box with "Coming soon" is `<div class="qr">` in both landing pages. Replace what is inside it with a picture of the real QR code, and put a link around it for those who already read the page on their phone.

## Rights

The name, the logo and the mascots are not free to reuse. The fonts are under the SIL Open Font License.
