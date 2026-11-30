# Bitly

Short links and QR codes from a publisher's own Bitly account, written into
their templates.

## What the publisher gets

Two functions a template can call once the plugin is installed and its
settings are filled in:

| In a template | What it puts there |
|---|---|
| `{{ bitly.shortenURL .article.url }}` | A short link for the address, such as `https://bit.ly/3xYzAbC` |
| `<img src="{{ bitly.qrCode .article.url }}" alt="QR code">` | A QR code that opens the address, as a PNG image |

`bitly.qrCode` takes a second, optional argument: what the QR code is called
in Bitly (`{{ bitly.qrCode .article.url "Front page" }}`).

There are no automations to add and no channels. **Test connection** checks
the access token.

## What the publisher needs from Bitly

- A Bitly account and an **access token**: in Bitly, Settings, API.
- Optional: a custom short domain, chosen under **Short domain**.
- Optional: a **Group**, when the account has more than one. Left empty, the
  account's default group is used.

Bitly counts links and QR codes against the account's monthly plan. Passport
keeps each result for 30 days, so the same address is asked for once, however
many members a send goes to. Each different address is one link or one QR
code in the account.

## Things to know

- **A QR code is a data URI image.** Bitly returns a QR code's picture as
  data and does not host it. It shows in a web page and in most feed readers.
  Many email programs, Gmail among them, do not show data URI images. For
  email, a short link is the dependable choice.
- **When Bitly cannot be reached** `bitly.shortenURL` puts the long address
  where the short one would be, and `bitly.qrCode` puts nothing. Neither
  stops a send. Wrap the image so nothing is shown without one:
  `{{ with bitly.qrCode .article.url }}<img src="{{ . }}" alt="QR code">{{ end }}`.
- **Use the same address for everyone.** An address that differs by member
  makes one link per member and is limited to 1,000 new links an hour for a
  send; members past that get the long address.

## What is in the plugin

| File | What it does |
|---|---|
| `actions/shorten.yaml` | `POST /v4/shorten`. The function `shortenURL` |
| `actions/qr.yaml` | `POST /v4/qr-codes`, then `GET /v4/qr-codes/{id}/image` as PNG. The function `qrCode` |
| `actions/user.get.yaml` | `GET /v4/user`, for the connection test |
| `actions/groups.get.yaml` | `GET /v4/groups`, the choices of the Group setting |
| `actions/domains.get.yaml` | `GET /v4/bsds`, the choices of the Short domain setting |
| `automations/ping.yaml` | The connection test |

## Not verified against Bitly

Everything here has only been dry-run with sampled answers; no call has been
made to Bitly. Check these with a real access token before release:

- `GET /v4/qr-codes/{id}/image` with `Accept: image/png` returns the PNG's
  bytes. Bitly's tutorial documents that header for its static QR endpoint;
  for this one it was read from a summary of the API description.
- `POST /v4/qr-codes` accepts `destination.long_url` with a `group_guid` and
  answers with `qrcode_id`.
- The names in a group (`guid`, `name`) from `GET /v4/groups`.
- Whether making the same QR code twice in an account is refused.
