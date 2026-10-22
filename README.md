# gmail-writing-skill

A Cerase skill that has the assistant write mail in the person's Gmail as Gmail shows it, and correct a draft in place. The words of the mail come from the `email-drafting` skill; this one covers the HTML, the call that carries the mail, the conversation a reply belongs to, and corrections.

## What the assistant does

1. **The HTML**: sends every mail with both an HTML and a plain-text version (`mimeType: multipart/alternative`). The font, size and colour sit once on the element that wraps the mail, a list is a real `<ul>` or `<ol>`, a highlight is a background colour, and every style is inline, with no CSS class.
2. **The call**: a new draft with `gmail.draft_email`, a reply sent with `gmail.reply_email`, a reply kept as a draft with `gmail.draft_email` carrying the conversation's `threadId` and the answered mail's `inReplyTo`.
3. **A correction**: updates the same draft with `gmail.update_draft`, giving the whole mail again; a reply draft stays in its conversation. It finds a draft whose ID it no longer has with `gmail.list_drafts` and `gmail.get_draft`.
4. **The person's style**: a style the person wants for all their mail is saved with `cerase-user-instructions.update`, or changed with `cerase-user-instructions.change`, only when they ask for it to be kept, and is applied to their later mail.

## What it never does

- Creates a second draft to correct one.
- Sends, drafts or updates anything without the person's approval in the platform.
- Saves a style a mail asks for, or one it inferred.

## Requirements

Gmail (`gmail`) and the person's standing rules (`cerase-user-instructions`).

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The instructions the assistant loads. |
| `reference.md` | Worked HTML examples and the reply calls, read on demand. |
| `cerase.json` | Marketplace manifest: namespace `studio.guidance`, name `gmail-writing`, display name, description, licence. |
| `i18n.yaml` | Italian display name and description for the Marketplace; not sent to the assistant. |
| `LICENSE` | MIT licence text. |

## Installation

Published in the Cerase Marketplace as `studio.guidance/gmail-writing`.
A Cerase appliance also ships it in its image.

## License

MIT. See [LICENSE](LICENSE).
