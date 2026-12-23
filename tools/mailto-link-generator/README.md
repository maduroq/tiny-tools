# Mailto Link Generator

Create a link that opens an email draft with the recipients, subject and message already filled in. Use it for recurring project updates, meeting requests or follow-ups.

## Open the tool

[Open Mailto Link Generator in your browser](https://htmlpreview.github.io/?https://github.com/maduroq/tiny-tools/blob/main/tools/mailto-link-generator/index.html) using third-party HTML Preview, or [download Mailto Link Generator](https://github.com/maduroq/tiny-tools/raw/refs/heads/main/tools/mailto-link-generator/index.html) and open it locally. You can rename [index.html](index.html) to `mailto-generator.html`. The downloaded file works offline without an account or installation.

## Create a link

1. Choose an example from **Templates** or start with **Blank template**. Replace the example address with your recipient’s email address. Separate multiple addresses with commas.
2. Write the subject and message. Use **Insert variable** or type a placeholder such as `{{PROJECT}}` wherever the project name should appear.
3. Enter the project name once under **Variables**. Check the highlighted text in **Email preview**. Unfilled placeholders stay in the email.
4. Choose **Copy link** to use the link on a page or in a document. Choose **Open email** to review a draft in your configured email app. You decide when to send it.

## Reuse a template

Choose **Templates → Save template file…** to download a JSON file with the subject, message and placeholders. It excludes recipient fields and variable values. Anything typed directly into the subject or message stays in the file.

Choose **Templates → Open template file…** to reuse it. **Clear values** lets you fill in new values without changing the template or recipients.

## Privacy and limits

**Anyone with the generated link can read the message and all recipient addresses, including Bcc.** Review the link before sharing it. Some browsers and email apps may truncate long links.

The downloaded tool processes your email locally. It remembers only your language and theme preferences when browser storage is available. You can switch between English and Dutch and choose the system, light or dark theme.

## License

Covered by the repository's [MIT license](../../LICENSE).
