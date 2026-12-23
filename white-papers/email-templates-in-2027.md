# Email Templates in 2027

*A white paper* · Dec 23, 2026 · @crookse

## Executive summary

As we head into 2027, teams should plan to keep building HTML emails for two very different versions of Outlook. **Classic Outlook for Windows is still in use, and the move to its replacement will still be under way in 2027, so we have a ways to go before email can be built like the rest of the web.**

The problem dates back to Outlook 2007, when Microsoft [stopped using Internet Explorer's engine to display email and switched to Word's](https://learn.microsoft.com/en-us/archive/blogs/michael_affronti/on-word-outlook-2007). Word supports only part of HTML and CSS, so developers fell back on tables for layout, inline styles, and special code that only Outlook reads.

The new Outlook for Windows fixes much of this by using a browser-based engine. Really Good Emails has a [detailed comparison of the two](https://reallygoodemails.com/school/blog/classic-vs-new-outlook-rendering-changes). In short:

| | Classic Outlook | New Outlook |
| --- | --- | --- |
| Engine | Microsoft Word | Browser-based (WebView2) |
| Layout | Needs tables | Handles `div` layouts |
| Background images and rounded corners | Need VML, Microsoft's old drawing markup | Work with normal CSS |
| Image sizes set in CSS | Ignored | Respected |
| Outlook-only conditional comments | Needed for workarounds | Ignored |

But the replacement is arriving slowly:

- **2021:** Microsoft announces its "One Outlook" plan.
- **2023:** New Outlook becomes generally available for personal accounts.
- **2024:** It becomes generally available for business accounts, but people have to opt in.
- **2027 (planned):** Starting in March, Microsoft [will recommend that administrators make new Outlook the default](https://learn.microsoft.com/en-us/microsoft-365-apps/outlook/get-started/guide-product-availability), but it won't switch organizations automatically, and people will still be able to go back to classic.
- **After that:** The final stage, when people can no longer go back, has no date. Microsoft promises at least 12 months' notice.

Classic Outlook isn't about to disappear, either. Microsoft has said it will be supported until at least 2029, and [reportedly extended that to at least 2035](https://office-watch.com/2026/classic-outlook-support-2035/) for Microsoft 365 work subscriptions in December 2026.

AI can shorten the work of moving to new Outlook and keeping up with it:

- **Migrating faster.** AI coding tools can search a large set of old templates for classic-only code, such as VML and conditional comments, and draft updated versions that work in both.
- **Staying up to date.** AI assistants can check Microsoft's published guidance on a schedule, summarize what changed, and point out which templates may be affected.

People still need to review the results and test them in both versions of Outlook. AI can miss rendering problems or rely on outdated advice, especially while Microsoft's dates keep moving.

So in 2027, one template will still have to work in both. The example below is written with that in mind: tables hold the layout together, conditional comments give classic Outlook the extra help it needs, and modern CSS is used only where the email still works without it.

## Example code

The example is plain JavaScript that builds a complete branded email. It has no imports, exports or dependencies, so you can paste it into any JavaScript project. You call one function, `buildHtml`, with a heading and the body HTML. It returns the finished HTML, ready to hand to whatever sends your email.

The email is a single white card, up to 700 pixels wide, on a gray background. From top to bottom, it has a banner image, the date, the heading, your content, a sign-off and a copyright footer.

These are the parts that matter most for working in both versions of Outlook:

| What the code does | Why |
| --- | --- |
| Builds the layout from tables | Classic Outlook can't be trusted with `div` layouts |
| Adds a fixed-width table inside conditional comments | Classic Outlook ignores `max-width`, so it needs a set width. Other email apps skip this code |
| Puts the important styles inline | The email still holds together if an app removes the `<style>` blocks |
| Sets the banner's size in HTML attributes as well as CSS | Classic Outlook ignores image sizes set in CSS |
| Uses newer CSS, such as the card's shadow, only as decoration | Nothing breaks where it isn't supported |

Two helper functions protect the email from bad input. `escapeHtml` makes plain text safe to place in HTML and rejects missing or invalid values. `constrainImages` adds CSS that keeps wide images inside the card.

Before using it, note what the code leaves to you:

- **Clean the body HTML first.** The `content` value isn't sanitized, so never pass in untrusted HTML.
- **Attach the banner.** The message needs an inline attachment with the content ID `bannerImage`.
- **Set image widths.** Give each image in your content a `width` attribute of 660 or less, because classic Outlook ignores the CSS that `constrainImages` adds.
- **Replace the branding.** The DDD name, link and sign-off are placeholders.

<details>
<summary>Show the example code</summary>

```javascript
/**
 * Maximum width of the email card, in pixels. Classic Outlook always uses this full width.
 * 600-640 is the more conservative choice.
 * @type {number}
 */
const EMAIL_WIDTH = 700;

/**
 * Banner height in pixels, derived from the source image's 700x218 ratio.
 * @type {number}
 */
const BANNER_HEIGHT = Math.round((EMAIL_WIDTH * 218) / 700);

/**
 * Inline font declaration, repeated on each cell because some clients don't inherit it.
 * @type {string}
 */
const FONT = 'font-family: Arial, Helvetica, sans-serif;';

// Replace these two with your own definitions if they already exist.
/**
 * Date shown at the top right of the email. Set once, when this file loads.
 * @type {string}
 */
const currentDate = new Date().toLocaleDateString('en-US', { year: 'numeric', month: 'long', day: 'numeric' });

/**
 * Year shown in the copyright line. Set once, when this file loads.
 * @type {number}
 */
const currentYear = new Date().getFullYear();

/**
 * Validates a plain-text value, then escapes it for use in HTML text or a quoted attribute.
 * Bad input throws instead of being coerced, so "undefined" or "[object Object]" never
 * reaches an email.
 *
 * @param {string|number} value - A string without control characters (tabs and line breaks
 *   are allowed), or a finite number.
 * @param {string} name - Name of the value, used in error messages.
 * @returns {string} The escaped text.
 * @throws {TypeError} If value is not a string or a finite number.
 * @throws {RangeError} If value contains control characters.
 *
 * @example
 * escapeHtml('Q4 <Updates> & "News"', 'header');
 * // => 'Q4 &lt;Updates&gt; &amp; &quot;News&quot;'
 *
 * @example
 * escapeHtml(undefined, 'header');
 * // throws TypeError: header must be a string or a finite number
 */
function escapeHtml(value, name) {
  if (typeof value !== 'string' && !Number.isFinite(value)) {
    throw new TypeError(`${name} must be a string or a finite number`);
  }

  const text = String(value);
  if (/[\u0000-\u0008\u000B\u000C\u000E-\u001F\u007F-\u009F]/.test(text)) {
    throw new RangeError(`${name} contains control characters`);
  }

  return text
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#39;');
}

/**
 * Adds inline max-width and height rules to every `<img>`, so wide images stay inside
 * the card in clients that strip `<style>`. Existing inline styles are kept.
 * Classic Outlook ignores these rules, so also set a `width` attribute that fits the card.
 *
 * @param {string} html - HTML fragment to process.
 * @returns {string} The fragment with image limits applied.
 *
 * @example
 * // No style attribute: one is added.
 * constrainImages('<p>Hi</p><img src="chart.png" width="1200">');
 * // => '<p>Hi</p><img style="max-width: 100%; height: auto;" src="chart.png" width="1200">'
 *
 * @example
 * // Existing style attribute: the rules are appended to it.
 * constrainImages('<img src="logo.png" style="border: 0">');
 * // => '<img src="logo.png" style="border: 0; max-width: 100%; height: auto;">'
 */
function constrainImages(html) {
  const rule = 'max-width: 100%; height: auto;';
  // Matches a style attribute whose value is in double quotes, single quotes or no quotes.
  const styleAttribute = /(\sstyle\s*=\s*)(?:(["'])([\s\S]*?)\2|([^\s"'>]+))/i;

  return html.replace(/<img\b[^>]*>/gi, (tag) => {
    if (!styleAttribute.test(tag)) {
      return tag.replace(/^<img/i, `<img style="${rule}"`);
    }

    return tag.replace(styleAttribute, (match, attribute, quote = '"', quoted, unquoted) => {
      const existing = (quoted ?? unquoted).trim().replace(/;$/, '');
      return `${attribute}${quote}${existing ? `${existing}; ` : ''}${rule}${quote}`;
    });
  });
}

/**
 * Wraps an HTML fragment in the branded, email-client-safe layout.
 *
 * The banner is loaded from `cid:bannerImage`, so the message must include an inline
 * attachment with that content ID.
 *
 * @param {Object} options - Template values.
 * @param {string|number} options.header - Plain-text heading, also used for the document title
 *   and in the banner's alt text. Escaped here.
 * @param {string} [options.content=''] - HTML fragment for the body, without doctype, `<html>`,
 *   `<head>` or `<body>`. NOT sanitized here: sanitize it and inline its CSS before calling.
 *   If missing, the body is left empty.
 * @returns {string} The complete HTML document for the email.
 * @throws {TypeError} If header is not a string or a finite number, or if content is not a string.
 * @throws {RangeError} If header contains control characters.
 *
 * @example
 * const html = buildHtml({
 *   header: 'Your report is ready',
 *   content: '<p>You can download it now.</p>',
 * });
 */
function buildHtml({
  header,
  content,
}) {
  const bodyHtml = content ?? '';
  if (typeof bodyHtml !== 'string') {
    throw new TypeError('content must be a string');
  }

  const title = escapeHtml(header, 'header');
  const body = constrainImages(bodyHtml);

  return `<!DOCTYPE html>
<html lang="en" xmlns:v="urn:schemas-microsoft-com:vml" xmlns:o="urn:schemas-microsoft-com:office:office">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="x-apple-disable-message-reformatting">
  <meta name="format-detection" content="telephone=no, date=no, address=no, email=no, url=no">
  <meta name="color-scheme" content="light only">
  <meta name="supported-color-schemes" content="light only">
  <title>${title}</title>
  <!--[if mso]>
  <xml>
    <o:OfficeDocumentSettings>
      <o:AllowPNG/>
      <o:PixelsPerInch>96</o:PixelsPerInch>
    </o:OfficeDocumentSettings>
  </xml>
  <style>
    table { border-collapse: collapse; }
    table, td, div, p, a, li, h1, h2, h3 { font-family: Arial, sans-serif; }
  </style>
  <![endif]-->
  <style>
    /* Enhancements only. The layout must still work if this block is stripped. */
    .content img { max-width: 100% !important; height: auto !important; }
    .content a { color: #005073; }
  </style>
  <style>
    /* Kept apart: a rule Gmail dislikes can make it drop the whole block it is in. */
    :root { color-scheme: light only; }
    a[x-apple-data-detectors] { color: inherit !important; text-decoration: none !important; }
  </style>
</head>
<body style="margin: 0; padding: 0; width: 100%; background-color: #f2f2f2; -webkit-text-size-adjust: 100%; -ms-text-size-adjust: 100%;">
  <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" bgcolor="#f2f2f2" style="width: 100%; table-layout: fixed; background-color: #f2f2f2;">
    <tr>
      <td align="center" style="padding: 20px 0;">
        <!--[if mso]>
        <table role="presentation" width="${EMAIL_WIDTH}" cellpadding="0" cellspacing="0" border="0" align="center"><tr><td>
        <![endif]-->
        <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" bgcolor="#ffffff" style="width: 100%; max-width: ${EMAIL_WIDTH}px; table-layout: fixed; margin: 0 auto; background-color: #ffffff; box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);">
          <tr>
            <td align="center" style="padding: 0; font-size: 0; line-height: 0;">
              <img src="cid:bannerImage" alt="${title} Image" width="${EMAIL_WIDTH}" height="${BANNER_HEIGHT}" border="0" style="display: block; width: 100%; max-width: ${EMAIL_WIDTH}px; height: auto; border: 0; outline: none; text-decoration: none; ${FONT} font-size: 18px; line-height: 27px; color: #005073;">
            </td>
          </tr>
          <tr>
            <td align="right" style="padding: 20px 20px 0; ${FONT} font-size: 12px; line-height: 18px; color: #555555; text-align: right;">
              ${escapeHtml(currentDate, 'currentDate')}
            </td>
          </tr>
          <tr>
            <td align="left" style="padding: 12px 20px 10px; ${FONT} text-align: left;">
              <h1 style="margin: 0; ${FONT} font-size: 18px; line-height: 27px; font-weight: bold; color: #005073;">${title}</h1>
            </td>
          </tr>
          <tr>
            <td align="left" style="padding: 0 20px; ${FONT} font-size: 14px; line-height: 21px; color: #333333; text-align: left; word-wrap: break-word; overflow-wrap: anywhere;">
              <div class="content">
${body}
              </div>
            </td>
          </tr>
          <tr>
            <td style="padding: 20px 20px 0;">
              <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="width: 100%;">
                <tr>
                  <td height="1" style="height: 1px; border-top: 1px solid #cccccc; font-size: 0; line-height: 0;">&nbsp;</td>
                </tr>
              </table>
            </td>
          </tr>
          <tr>
            <td align="left" style="padding: 20px; ${FONT} font-size: 14px; line-height: 21px; color: #333333; text-align: left;">
              Thanks, and have a great day,<br><strong>DDD team.</strong>
            </td>
          </tr>
          <tr>
            <td align="left" bgcolor="#f9f9f9" style="padding: 20px; background-color: #f9f9f9; ${FONT} font-size: 12px; line-height: 18px; color: #555555; text-align: left;">
              <a href="https://www.ddd.com/" style="color: #555555; text-decoration: none;">DDD.com</a><br><br>
              &copy; ${escapeHtml(currentYear, 'currentYear')} DDD and/or its affiliates. All rights reserved.
            </td>
          </tr>
        </table>
        <!--[if mso]>
        </td></tr></table>
        <![endif]-->
      </td>
    </tr>
  </table>
</body>
</html>`;
}
```

</details>

## Sources

1. Michael Affronti, Microsoft. [On Word & Outlook 2007...](https://learn.microsoft.com/en-us/archive/blogs/michael_affronti/on-word-outlook-2007) January 19, 2007. Why Outlook switched to Word's engine.
2. Elisa Battigelli, Really Good Emails. [Classic Outlook vs the new Outlook: what's actually changing](https://reallygoodemails.com/school/blog/classic-vs-new-outlook-rendering-changes). July 23, 2026. Rendering differences and the 2021–2024 rollout dates.
3. Microsoft Learn. [Stages of migration to new Outlook for Windows](https://learn.microsoft.com/en-us/microsoft-365-apps/outlook/get-started/guide-product-availability). Updated December 4, 2026. Plans for March 2027, the final stage, and support until at least 2029.
4. Office Watch. [Classic Outlook support extended to 2035: who's covered](https://office-watch.com/2026/classic-outlook-support-2035/). December 16, 2026. The reported extension to at least 2035.
