Live: https://stoyankym.github.io/pawcountants-site/

# Pawcountants website

The landing page and the privacy policy of [Pawcountants](https://github.com/StoyanKYM/pawcountants), in English and in Bulgarian. Plain HTML and CSS: nothing to install and nothing to build. Open `index.html` in a browser to see it.

| File                              | What it is                                                                                                         |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `index.html`, `bg/index.html`     | The landing page                                                                                                   |
| `privacy.html`, `bg/privacy.html` | The privacy policy                                                                                                 |
| `style.css`                       | The look of all pages                                                                                              |
| `images/`                         | The mascots, the pictures of the app with invented expenses, and `share.png`, which other apps show next to a link |
| `fonts/`                          | Nunito and PT Mono, with their licenses                                                                            |

## Rules

- Change both languages together. The pages in `bg/` have the same parts in the same order.
- Load nothing from other websites: no fonts, no analytics, no videos. The privacy policy promises it.
- The line `Content-Security-Policy` in the `<head>` makes the browser refuse everything that comes from another website. If something new does not show up, look there first.
- When the app starts to send or keep anything new, change the privacy policy first, with a new date.
- The address of the site stands in the `<head>` of all four pages. If the site moves, replace it there.
- The email in both privacy policies is also in the app: in `src/constants/links.ts` and in its README. Change it everywhere together.

## When there is an APK

The box with "Coming soon" is `<div class="qr">` in both landing pages. Replace what is inside it with a picture of the real QR code, and put a link around it for those who already read the page on their phone.

## Rights

The name, the logo and the mascots are not free to reuse. The fonts are under the SIL Open Font License.
