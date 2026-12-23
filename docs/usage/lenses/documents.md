# :material-file-document-outline: documents

The PDF and Office documents a domain or organization publishes, and what they
give away: authors, software, user accounts, and the people and contacts in them.
Part of [`amass lens`](../lenses.md).

```bash
amass lens documents -d example.com
amass lens documents -org "Example Corp"
```

## What you get

- How many documents are stored, by type, and how many were read from a web
  archive's copy.
- The authors, the software and the user accounts they name, with how many
  documents name each.
- The places and cameras recorded in the photos inside them.
- Then each document, the most revealing first, with its title and dates, what it
  mentions, and any other address serving the same file.

## Example

For made-up data on `owasp.org`:

```text
Documents published by owasp.org and OWASP Foundation: 2 stored (1 read from a web archive's copy) (39 reads).

Authors named in metadata:
  John Smith: 1

Software that made them:
  Microsoft Word: 1

User accounts the documents reveal:
  jsmith: 1

Documents (most revealing first):
  https://www.owasp.org/it/plan.pdf (application/pdf, 48213 bytes, archive copy)
    title: IT Strategic Plan
    authors: John Smith
    made with: Microsoft Word
    accounts: jsmith
    emails: jsmith@owasp.org
    own names: vpn.owasp.org
    same file at: https://www.owasp.org/old/plan.pdf
```

## Reading it

- **A user account shows how the organization writes its login names.** One is
  often enough to guess the others.
- **An internal host name** in a document, such as a VPN's, may be missing from
  the DNS data.
- **Treat names and photo positions with care.** They are personal, and a photo
  may have been taken at someone's home.
- Clean a document's metadata before you publish it again, and remember that
  archives keep old copies.

## See also

- [Documents](../../ai/documents.md): how they are found and read
- [`contacts`](contacts.md) · [`accounts`](accounts.md) ·
  [`disclosure`](disclosure.md)

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
