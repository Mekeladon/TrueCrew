# Brand fonts

The Brand Guide sets **Brothers Bold** for headers and **Gotham Rounded** for body text.
Both are paid fonts, so their files are **not** kept in this public repository.
`index.html` uses them in this order, and falls back to the free stand-ins
(Alfa Slab One and Nunito) when a brand font isn't available:

1. **Installed on the computer.** If the fonts are installed on the viewer's computer, they're used automatically. Nothing to set up.
2. **Adobe Fonts web project (Brothers).** Brothers is on Adobe Fonts, and its license allows websites through a web project.
   In Adobe Fonts, add *Brothers* (Bold) to a web project, add `mekeladon.github.io` to the project's domains,
   then paste the project ID into `ADOBE_PROJECT_ID` near the top of `index.html`.
   Gotham Rounded is not on Adobe Fonts.
3. **Licensed webfont files (Gotham Rounded, or Brothers bought with a self-hosting license).**
   Buy a *web* license from the foundry (Hoefler&Co / typography.com for Gotham Rounded),
   put the `.woff2` files in this folder, create `fonts/fonts.css` below, and set `SELF_HOSTED: true` in `index.html`.
   Note: files in a public GitHub repo can be downloaded by anyone. Check that your license allows that.

Example `fonts/fonts.css` (rename the files to match yours):

```css
@font-face{font-family:"TC Head";font-weight:700;src:url("BrothersBold.woff2") format("woff2")}
@font-face{font-family:"TC Body";font-weight:400;src:url("GothamRounded-Book.woff2") format("woff2")}
@font-face{font-family:"TC Body";font-weight:400;font-style:italic;src:url("GothamRounded-BookItalic.woff2") format("woff2")}
@font-face{font-family:"TC Body";font-weight:500;src:url("GothamRounded-Medium.woff2") format("woff2")}
@font-face{font-family:"TC Body";font-weight:700;src:url("GothamRounded-Bold.woff2") format("woff2")}
```
