# Bitly

Short links and QR codes from a publisher's own Bitly account, written into
their templates.

## What the publisher gets

Two functions a template can call once the plugin is installed and its
settings are filled in:

| In a template | What it puts there |
|---|---|
| `{{ bitly.shortenURL .article.uri }}` | A short link for the address, such as `https://bit.ly/3xYzAbC` |
| `{{ bitly.qrCode .article.uri }}` | The QR code itself: an image that opens the address when scanned |

`bitly.qrCode` takes two more arguments, both optional: the image's size in
pixels (200 unless given) and what the QR code is called in Bitly:
`{{ bitly.qrCode .article.uri 300 "Front page" }}`.

And one extension, on an article's Extensions menu:

| Extension | What it does |
|---|---|
| **Create QR Code** | Makes a QR code for the article and saves its image under Assets, with an address of its own. Run again, it replaces the image and keeps the address |

There is nothing to add and there are no channels. **Test connection**
checks the access token.

## What the publisher needs from Bitly

- A Bitly account and an **access token**: in Bitly, Settings, API.
- Optional: a custom short domain, chosen under **Short domain**.
- Optional: a **Group**, when the account has more than one. Left empty, the
  account's default group is used.

Bitly counts links and QR codes against the account's monthly plan. Passport
keeps each result for 30 days, so the same address is asked for once, however
many members a send goes to. Each different address is one link or one QR
code in the account.

## For other plugins and automations

The work is in ordinary actions, and each function is a thin wrapper over
one. A step calls the action directly:

| Action | Does | Returns |
|---|---|---|
| `bitly/link.create` | Makes a short link for `url` | `link`, `id` |
| `bitly/qr.create` | Makes a QR code for `url`, with an optional `title` | `qrcode_id` |
| `bitly/qr.image` | Makes a QR code and reads its picture | `qrcode_id`, `image` (base64 PNG), `data_uri` |

```yaml
- id: short
  name: Shorten the article's address
  action: bitly/link.create@^1
  with:
    url: "${{ article.uri }}"
```

Another plugin names Bitly under `requires` to use them (guide 1.6).

## Things to know

- **`bitly.qrCode` writes the whole image.** The template needs no `img`
  tag of its own. Bitly returns a QR code's picture as data and does not
  host it, so the picture travels inside the page. It shows in a web page
  and in most feed readers. Many email programs, Gmail among them, do not
  show such images.
- **For email, use the extension.** Create QR Code saves the image as an
  asset with its own address, which email programs do show. Put that asset
  in the template as any other image.
- **When Bitly cannot be reached** `bitly.shortenURL` puts the long address
  where the short one would be, and `bitly.qrCode` puts nothing. Neither
  stops a send.
- **Use the same address for everyone.** An address that differs by member
  makes one link per member and is limited to 1,000 new links an hour for a
  send; members past that get the long address.

## What is in the plugin

| File | What it does |
|---|---|
| `actions/link.create.yaml` | `POST /v4/shorten`. Returns the short link and its Bitly id |
| `actions/shorten.yaml` | `link.create`. The function `shortenURL` |
| `actions/qr.create.yaml` | `POST /v4/qr-codes`, in the group of the settings or the account's default |
| `actions/qr.image.yaml` | `qr.create`, then `GET /v4/qr-codes/{id}/image` as PNG. Returns the picture |
| `actions/qr.yaml` | `qr.image`. The function `qrCode`, which wraps the picture in an `img` element |
| `automations/qr-code.yaml` | The Create QR Code extension: `qr.create`, then the image saved as `qr-code-<article id>.png` |
| `actions/user.get.yaml` | `GET /v4/user`, for the connection test |
| `actions/groups.get.yaml` | `GET /v4/groups`, the choices of the Group setting |
| `actions/domains.get.yaml` | `GET /v4/bsds`, the choices of the Short domain setting |
| `automations/ping.yaml` | The connection test |

## Checked against Bitly

On 2026-11-30 every action was run against Bitly with a real access token:
the account, groups and domains were read, a short link was made, and a QR
code was made and its PNG returned (512 by 512 pixels, about 16 KB).

Not yet run for real: the Create QR Code extension's last step, which saves
the image as an asset and so needs a Passport site. Its Bitly calls are the
same ones the function makes. Whether Bitly refuses the same QR code made
twice in one account was not tried.
