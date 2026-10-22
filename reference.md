# Writing mail in Gmail — examples and the reply calls (read on demand)

## A whole mail, as Gmail shows it

A mail in dark blue Georgia at 15px, with a list and one highlighted date. The style sits once, on the wrapping `<div>`:

```html
<div style="font-family:Georgia,serif;font-size:15px;color:#1f3a6e">
<p style="margin:0 0 12px 0">Buongiorno Marco,</p>
<p style="margin:0 0 12px 0">ti riassumo i punti della riunione di ieri:</p>
<ul>
<li>la consegna resta fissata al <span style="background-color:#fff2a8">14 novembre</span>;</li>
<li>il preventivo aggiornato arriva entro venerdì;</li>
<li>la prossima riunione è martedì alle 10.</li>
</ul>
<p style="margin:0 0 12px 0">Il documento completo è <a href="https://example.com/verbale">nella cartella condivisa</a>.</p>
<p style="margin:0">Un saluto,<br>Giulia</p>
</div>
```

The `body` of the same mail is that text without tags: the list items each on their own line starting with «- », the link as `[nella cartella condivisa](https://example.com/verbale)`.

## Each element

| asked | written as |
|---|---|
| a font or a size for the whole mail | `font-family` and `font-size` on the wrapping `<div>` |
| a colour for the whole mail | `color` on the wrapping `<div>` |
| a colour for some words | `<span style="color:#c0392b">…</span>` on those words |
| a highlight | `<span style="background-color:#fff2a8">…</span>` on the highlighted words |
| a list | `<ul><li>…</li></ul>`, or `<ol>` when the order counts |
| a paragraph | `<p style="margin:0 0 12px 0">…</p>` |
| a line break inside a signature or an address | `<br>` |
| bold, italics | `<b>…</b>`, `<i>…</i>` |
| a link | `<a href="<address>">words</a>` on the words it belongs to |
| a table the person asked for | `<table style="border-collapse:collapse">` with `style="border:1px solid #cccccc;padding:4px 8px"` on each `<td>` |

Common colours named in words, as hex: black `#000000`, dark grey `#444444`, red `#c0392b`, dark red `#8b0000`, orange `#e67e22`, yellow highlight `#fff2a8`, green `#27ae60`, dark green `#1e6b3a`, blue `#2e6fd8`, dark blue `#1f3a6e`, purple `#7b3fa0`, violet `#8e44ad`, pink `#d63384`, brown `#7a4b2a`. A shade the person describes more precisely is chosen to match it.

## Correcting a style on a draft

The person asks for the text in purple instead of black: change `color` on the wrapping `<div>` to `#7b3fa0`, keep every other part of the mail, and send the whole mail again with `gmail.update_draft` on the same `draftId`. Do not add `color` to each `<p>`.

The person asks for the points as a list: put each point in an `<li>` inside one `<ul>`, and remove the dashes or numbers typed at the start of the lines.

## A reply kept as a draft

Read the mail first: `call_recipe("gmail.read_email", {"messageId": "<id>"})`. It shows the Thread ID, the Message-ID, and who a reply to everyone goes to.

```
call_recipe("gmail.draft_email", {
  "to": ["<each address read_email shows under Reply-all To>"],
  "cc": ["<each address under Reply-all Cc>"],
  "subject": "Re: <the mail's subject>",
  "body": "<plain text>",
  "htmlBody": "<html>",
  "mimeType": "multipart/alternative",
  "threadId": "<the Thread ID read_email shows>",
  "inReplyTo": "<the Message-ID read_email shows>"
})
```

Leave someone out only when the person asks; add someone the mail did not reach only when the person names them.

## A reply sent at once

```
call_recipe("gmail.reply_email", {
  "messageId": "<id>",
  "body": "<plain text>",
  "htmlBody": "<html>",
  "mimeType": "multipart/alternative"
})
```

## Finding a draft whose ID you no longer have

`call_recipe("gmail.list_drafts", {})` lists each draft's ID, subject, recipients and date. Pick the one whose subject and recipients match the mail the person means; when two match, ask which one. `call_recipe("gmail.get_draft", {"draftId": "<id>"})` reads that one before you update it.
