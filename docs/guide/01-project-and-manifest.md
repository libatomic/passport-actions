# 1. Project and manifest

## 1.1 A plugin project

A plugin is a folder with `plugin.yaml` at its root. Every definition is
YAML with the extension `.yaml`. What a file is follows from the folder it is
in; the manifest does not list them.

```
plugins/campaign-monitor/
  plugin.yaml                     the manifest
  automations/new-subscriber.yaml one automation definition per file
  channels/…                      one channel definition per file
  actions/subscriber.add.yaml     one action per file
  schemas/subscriber.yaml         one schema per file
  templates/post.yaml             Passport templates the plugin ships
  assets/icon.svg                 icons and images the plugin shows
  docs/getting-started.md         help pages, shipped with the plugin
  tests/new-subscriber.yaml       test cases; never shipped
  README.md                       shown in the registry
```

A plugin is software other people install and rely on. Everything a
publisher sees of it travels in the project: its name and description, its
icons, its forms and their help text, its help pages and how to reach
support.

**`assets/`** holds SVG and PNG files, each up to 256 KB. An `icon` key
anywhere in the plugin may name one by its path in the project
(`icon: assets/lists.svg`). Icons are drawn square; give an SVG a square
`viewBox` and a PNG at least 128 pixels a side.

**`docs/`** holds help pages in Markdown, one page per file, its first
`# heading` the page's title. They are shipped with the plugin and shown
with it in the admin and the registry. A link from any `help` text or page
to another page is written as its path (`[Choosing a list](docs/lists.md)`).
Write them for the publisher: what to set up at the vendor, what each
automation and channel does, what to do when something fails. Images in a
page come from `assets/`.

**`templates/`** holds Passport templates the plugin ships for its channels
and extensions to use, one per file. Installing the plugin adds them to the
site as templates the publisher can use as they are or copy and change
([6.8](06-channels.md#68-templates)).

A folder with a `plugin.yml` (no `a`) is a v1 or 2.3-format project and is
not covered by this guide.

Names:

| Thing | Rule | Example |
|---|---|---|
| Plugin `id` | lowercase letters, digits and single hyphens, up to 64 characters. The plugin's short name: what it goes by in references and, unless the name is taken, on a site. It does not have to be unique ([1.2](#who-a-plugin-is-uuid-and-id)) | `campaign-monitor` |
| Plugin `uuid` | a UUID, written once when the project is created; never changes. It is who the plugin is | `0193b2c4-7a10-7c3e-9f41-5d2a8e6b1c07` |
| Automation key, channel name | same rule as an id | `new-subscriber`, `facebook-post` |
| Action and schema name | lowercase letters, digits, hyphens, underscores and dots | `subscriber.add`, `user.email.opt_in` |
| Template | the file name, same rule as an id; what defaults refer to (its `name:` is only the label) | `post`, `show-notes` |
| File | the name, plus `_<major>` from major version 2 on, plus `.yaml` | `subscriber.add.yaml`, `subscriber.add_2.yaml` |

## 1.2 `plugin.yaml`

```yaml
format: 2
uuid: 0193b2c4-7a10-7c3e-9f41-5d2a8e6b1c07
id: campaign-monitor
name: Campaign Monitor
description: Keep a Campaign Monitor list in step with your Passport subscribers.
icon: assets/icon.svg
category: email
docs_url: https://docs.passport.online/plugins/campaign-monitor
support:
  url: https://help.example.com/campaign-monitor
  email: plugins@example.com
visibility: public
requires:
  passport: "^2.3.0"
allowed_hosts:
  - api.createsend.com
settings:
  type: object
  required: [api_key, client_id]
  properties:
    api_key:   { type: string, title: API key, secret: true }
    client_id: { type: string, title: Client id, pattern: "^[0-9a-f]{32}$" }
test: ping
```

| Key | Required | Meaning |
|---|---|---|
| `format` | yes | `2`. A `plugin.yaml` that does not say so is refused |
| `uuid` | yes | Who the plugin is ([below](#who-a-plugin-is-uuid-and-id)). Passport Studio writes it when the project is created. Never change it |
| `id` | yes | The plugin's short name |
| `name` | yes | Shown in the registry and the admin |
| `description` | yes | One or two sentences: what the publisher gets |
| `icon` | no | A file in `assets/`, or an https URL to an SVG or PNG |
| `category` | no | Registry grouping: `email`, `audio`, `social`, `commerce`, `analytics`, `content`, `other` |
| `docs_url` | no | Documentation kept outside the plugin, if any. Pages in `docs/` are preferred: they ship with the version they describe |
| `support` | no | How a publisher reaches whoever supports the plugin: `url` (https), `email`, or both. Shown on the plugin's page and in the registry |
| `visibility` | no | `public` (default) or `restricted` (offered only to sites an operator grants it to) |
| `requires` | yes | What the plugin needs ([1.5](#15-requires)). `passport` is required |
| `allowed_hosts` | when it calls out | The hosts `http.*` may reach: a host name, or `*.example.com` (every subdomain, but not `example.com` itself). No IP addresses. Nothing else is reachable, whatever the site's own allowlist says. A host a listed one redirects to must be listed too ([below](#where-http-may-connect)) |
| `settings` | no | The plugin's shared settings, a [form schema](02-field-schema.md) |
| `test` | no | Key of an automation with a manual trigger and no inputs that proves the settings work. The admin runs it for "Test connection" |
| `namespace` | when it has functions | What a template calls the plugin's functions under, as in `{{ bitly.shortenURL .article.uri }}` ([4.6](04-actions.md#46-template-functions)). A lower-case letter, then letters and digits (`bitly`, `campaignMonitor`), up to 32. Not the name of a function templates already have. One plugin's on a site: when a second plugin with the same namespace is installed, it is given another (`bitly2`), as its name is ([below](#who-a-plugin-is-uuid-and-id)) |

Never write `version`; the registry assigns it at release and a
hand-written value is rejected.

### Who a plugin is: `uuid` and `id`

Two keys name a plugin, and they do different jobs.

**`uuid` is who the plugin is.** Passport Studio writes one when it creates
the project (a version 7 UUID), and it stays with the plugin for good:
through every release, a change of `id` or `name`, a move to another
registry. Everything that has to tell one plugin from another goes by it: a
registry, a site deciding whether a plugin is already installed or which
one an upgrade is for, and another plugin that depends on this one
([1.6](#16-depending-on-another-plugin)). Nobody has to agree on it or
reserve it, so two people who have never heard of each other cannot
collide.

- Do not copy it into another plugin. A project made by copying one gets a
  new `uuid`, unless it is the same plugin carried on.
- A plugin with no `uuid` is refused by the check, with the line to add.
  `passport-plugin uuid` prints a new one.
- A registry refuses a release whose `uuid` another of its plugins has, and
  one whose `uuid` differs from the plugin's last release. A release
  changes nothing about it: the registry writes only `version`.

**`id` is its short name**: readable, and what people type. It is the
prefix of the plugin's own references (`campaign-monitor/subscriber.add`),
the name other plugins call it by unless they choose another, and the name
it goes by on a site unless that is taken. It is not unique in the world,
and nothing breaks when two plugins share one. The Passport registry still
keeps one plugin per `id`, since the `id` is its folder there.

**On a site** an installed plugin goes by one name, which is where its
settings and secrets are kept and what its page, its API routes and its
templates are named by. That name is the plugin's `id` when no other
plugin on the site has it. When one does, the site takes the next free
name by adding a number: `spotify-2`, then `spotify-3`. The publisher may
type another name at install. It is fixed once the plugin is installed;
uninstall and install again to change it. A template namespace is settled
the same way (`bitly`, then `bitly2`), and the publisher is shown the name
their templates will use.

Nothing in a plugin's files depends on the name a site gives it. Its own
references keep the `id` it was written with, and a run reads `settings`
and `secrets` without naming the plugin at all.

### Where `http.*` may connect

`allowed_hosts` is the list of hosts a plugin may call. On top of the list
the engine holds every `http.*` step to a few rules that nothing in a plugin
or on a site can change. Each one fails the step, with a message that says
which rule it was.

| Rule | What fails | What to do |
|---|---|---|
| **A redirect is followed only to an allowed host**, at most 5 in a row | A vendor that answers from one host and redirects to another (an API that sends a download to its CDN): `api.example.com redirected the request to files.example-cdn.com, which was not followed: host "files.example-cdn.com" is not one plugin acme is allowed to reach`. The step is not retried | List the second host in `allowed_hosts` as well. Find it by reading the message, or the vendor's documentation |
| **The step's headers stay with the host it named** | After a redirect to another host, or from `https` to `http`, the second request goes without the `headers` the step set (an `Authorization`, an API key, a cookie). Only `Content-Type` and `Accept` go along, so a second host that wants the credential answers 401 or 403 | Do not rely on the redirect. Call the second host directly, in a step of its own that names it in `url` and sets the headers it needs |
| **Public addresses only** | A host that resolves to the machine Passport runs on, a private network or any other address that is not public: `host "…" is not at a public address`. That includes `localhost`, and a public name that points at a private address | Call the vendor's public API. A service on a private network cannot be reached from a plugin |
| **Ports 80 and 443 only** | A URL naming another port: `port 8080 of api.example.com is not one a workflow may reach; only 80 and 443 are`. Refused before anything is connected to | Use the vendor's standard `https` address. If the vendor only listens elsewhere, say so; do not work around it |
| **`http` or `https`, with no user name or password in the URL** | `https://user:secret@api.example.com/…` | Send credentials in `headers`, from `secrets` |

The same rules hold for an address the server fetches for you: the `url` of
`asset.create` and `asset.update` must be on an allowed host, at a public
address, on port 80 or 443, and so must every redirect on the way to the
file ([9.4](09-files-and-binary.md#94-working-with-assets)).

These rules also hold in a dry run with `--live-http`
([10.2](10-testing-review-release.md#102-test-cases)). One thing lifts one
of them, for a stand-in of a vendor's service that runs on your own
machine: in a dry run with `--live-http-local`, and on the server inside
Passport desktop, an `http` step may also reach **this machine** (a loopback
address), on any port. The host must still be in `allowed_hosts`. A manifest
cannot list `localhost` or an address, so name the stand-in under
`.localhost` (`stripe.localhost`, called as `http://stripe.localhost:12111`);
such a name always means this machine. A private network stays out of
reach, redirects are still checked, and a hosted Passport server never
allows any of it. Take the `.localhost` host out of `allowed_hosts` before
the plugin is pushed for review.

Unknown keys are an error in every v2 file. A typo is reported, not ignored.

YAML anchors and aliases (`&name`, `*name`) may be used within one file to
avoid repeating a block. They do not reach across files; share across files
with a schema or an action. Passport Studio keeps them as written. Merge keys
(`<<:`) are not supported; write the block out.

## 1.3 Versions

Two different things carry a version.

**The plugin's release version** is assigned by the back office when a change
is released. The operator chooses "a fix", "something new" or "a breaking
change" and the next number follows. The first release is 1.0.0.

**Each definition's own version** (`version:` in every schema, action,
automation and channel) is written by you, as semver:

| Change | Bump | File |
|---|---|---|
| A fix that changes no contract | patch, `1.2.0` to `1.2.1` | same file |
| Something added that existing users are unaffected by | minor, `1.2.1` to `1.3.0` | same file |
| Anything that breaks an existing user | major, `1.3.0` to `2.0.0` | a **new file**, `<name>_2.yaml`; the old file stays |

One file per major version. The file's `version` must agree with its name:
`subscriber.add_2.yaml` holds `version: 2.x.y`. A definition's first version
is `1.0.0`; there is no major 0.

What counts as breaking:

| Kind | Breaking |
|---|---|
| Schema | removing a property, adding a required one, narrowing a type, format, enum or range |
| Action | a breaking change to its `inputs` or `outputs` schema, or doing something materially different |
| Automation | a breaking change to its `settings` or `inputs`; changing what starts it |
| Channel | a breaking change to its `settings` or `distribution` form; changing `delivery`, `audience` or `content_type`; removing a flow |

Keeping the old major beside the new one is what lets things move at their
own pace: an automation a publisher added from `new-subscriber.yaml` keeps
running on major 1 until they move it to major 2 and fill in whatever
changed. Remove an old major only in a later release, once nothing uses it.

A push for review is refused when a definition's content changed since the
last release and its version did not go up.

## 1.4 References

A definition refers to another by name and version range. References are
resolved when the plugin is built and **pinned** to an exact version in the
released package, so a release never changes underneath a publisher.

The one exception is `passport/…`: the server keeps one file per major and
updates it in place, so a built package refers to Passport's schemas as
`@^<the version it was built against>`, and records the exact version it saw.

| Referring to | Written as | Example |
|---|---|---|
| A built-in action | its name | `action: http.post` |
| A plugin action | `<plugin>/<name>@<range>` | `action: campaign-monitor/subscriber.add@^1` |
| A schema | `<plugin>/schemas/<name>@<range>` | `$ref: campaign-monitor/schemas/subscriber@^1` |
| A built-in schema | `passport/schemas/<name>@<range>` | `$ref: passport/schemas/user.created@^1` |

Inside the same plugin the range may be left off, and the newest major in the
folder is used:

```yaml
- id: add
  action: campaign-monitor/subscriber.add
```

A reference to another plugin, or to `passport`, must carry a range.

## 1.5 `requires`

Any definition may say what it needs. `plugin.yaml` must.

```yaml
requires:
  passport: "^2.3.0"        # the server version
  acme-api:                 # another plugin, see 1.6
    uuid: 0193b2c5-11d0-7b6a-8c02-4e9f3a7d5b21
    version: "^1.2.0"
```

| Range | Matches |
|---|---|
| `^2.3.0` | 2.3.0 and up, below 3.0.0 |
| `~2.3.0` | 2.3.0 and up, below 2.4.0 |
| `>=2.3.0, <2.6.0` | both conditions; **a comma means "and"** (npm uses a space; Passport does not) |
| `^2.3.0 \|\| ^3.0.0` | either |
| `2.3.0 - 2.5.0`, `2.3.x` | a span; any patch of 2.3 |

Two differences from npm. A space between conditions is an error here: use
a comma. And below 1.0 the caret still holds only the major: `^0.2.3` admits
`0.9.0`, where npm would stop at `0.3.0`; write `~0.2.3` for that.

The server's version is `passport`. The 2.3-format name for it, `atomic`,
is not accepted in a v2 manifest. `passport` and `atomic` cannot be used as
plugin ids or as the name of a required plugin, and a plugin cannot require
itself, by its `uuid` or under its own `id`. Only `plugin.yaml` names other
plugins; a definition's own `requires` holds `passport` alone.

A plugin's effective requirement is everything its files require together.
If an action needs a function that arrived in 2.4.0, put
`requires: { passport: "^2.4.0" }` on that action; the build raises the
plugin's requirement for you.

A site on a server that does not satisfy the requirement is not offered that
version of the plugin; it is offered the newest one it can run.

You do not list the built-in actions you use. The build works that out and
records it, and a server that lacks one of them refuses the install.

## 1.6 Depending on another plugin

A plugin may use another plugin's actions and schemas.

```yaml
# plugin.yaml
requires:
  passport: "^2.3.0"
  acme-api:
    uuid: 0193b2c5-11d0-7b6a-8c02-4e9f3a7d5b21
    version: "^1.2.0"
```

The `uuid` says which plugin; `version` says which of its releases. The key,
`acme-api` here, is **the name this plugin calls it by**: every reference to
it starts with that name. Use the other plugin's own `id` unless you have a
reason not to, and Passport Studio does that for you when you add a
dependency from the registry. A reason not to: two plugins you depend on
have the same `id`, or one has yours. Then give one of them another name:

```yaml
requires:
  passport: "^2.3.0"
  spotify:                                        # Spotify's own plugin
    uuid: 0193b2c6-02aa-7e15-b7d3-91c4f0a86e52
    version: "^1"
  spotify-charts:                                 # somebody else's, also called spotify
    uuid: 0193b2c6-9f31-7a48-a6c9-3b7e12d4f805
    version: "^2.1.0"
```

The name follows the rule for an `id`. It is yours alone: it changes
nothing in the other plugin and nothing a publisher sees.

```yaml
# automations/sync.yaml
steps:
  - id: add
    action: acme-api/contact.add@^1
    with:
      api_key: "${{ secrets.api_key }}"
      email: "${{ trigger.body.email }}"
```

**Dependencies are included at release.** When the plugin is built, the
actions and schemas it actually uses from `acme-api` (and whatever those use)
are copied into the released package and pinned. The released plugin is
self-contained: the site installs one package, its content hash covers
everything in it, and a later release of `acme-api` changes nothing until
this plugin is released again.

The copies live in the package under `_deps/<name>/actions/` and
`_deps/<name>/schemas/`, `<name>` being the name you call the plugin by.
References to them keep their written form, `<name>/<name of the
action>@<x.y.z>`, and resolve to the copy. A dependency's own dependencies
are copied the same way. The build tells plugins apart by `uuid`, so it
does not matter what a dependency called the plugins it used: a copied
file's references are rewritten to the names this package has for them,
and a plugin you did not name yourself (one a dependency uses) is copied
under the name it came with, with a number added if that name is already
another plugin's in this package (`lib-2`).
`_build.json` records the `uuid` and version behind every name.

What follows from that:

- The publisher installs only your plugin. `acme-api` does not appear on
  their site.
- **Settings are not shared.** An included action runs as part of your
  plugin. It reads *your* settings, so a library action should take what it
  needs (credentials, ids) as inputs and not read `settings` at all. The
  check warns when an action used from another plugin reads `settings` or
  `secrets`.
- **Hosts are yours to allow.** If an included action calls
  `api.acme.example`, your `allowed_hosts` must list it. The check tells you
  which are missing.
- Only actions and schemas can be used from another plugin. Automations and
  channels cannot.
- Dependencies may have dependencies, to a depth of 8. A cycle is an error,
  and so is a build that would need two versions of one plugin, or a
  dependency that leads back to the plugin being built. All three are told
  by `uuid`.
- Listing one plugin under two names is an error.
- A plugin in `requires` that nothing uses is a warning, and is not copied.
- The effective server requirement includes what the copied actions require.

## 1.7 Registries and where a plugin can go

A plugin reaches a site in one of three ways:

| Where | Who publishes | Who can install |
|---|---|---|
| **The Passport registry** (official) | Passport operators only, after review | Every publisher on a compatible server (or the sites it is granted to, when `visibility: restricted`) |
| **The community registry** | Publishers and other developers, after the review the registry sets | Publishers who choose to install community plugins |
| **One instance, directly** | A publisher on their own instance, or an operator on an instance they have access to | That instance only |

The community registry is specified here so plugins are written for it
from the start; it is not built yet. The two registries share this
format, this guide and the same checks: a plugin that passes in one passes
in the other. A plugin is the same plugin in both, and on any site, by its
`uuid`; two plugins that share an `id` are told apart by it, and a site
gives the second one installed another name
([1.2](#who-a-plugin-is-uuid-and-id)).

**Directly on an instance.** Passport Studio can install a plugin on an
instance without a registry:

- A **publisher** signs Passport Studio in to their own instance, the way
  `atomic-cli login` does: the Studio opens the instance's admin, the
  publisher approves it there, and the instance gives the Studio a token for
  that instance only. With the instance's **Passport Studio** feature turned
  on (by Passport, in the back office), the publisher can build, test and
  install their own plugins and automations on it, to extend their site
  their own way. Without it they can still build and test on Passport
  desktop on their own computer. Template work with Scout is always open to
  a publisher signed in to their own instance.
- An **operator** signed in to the back office can install a plugin they
  are working on onto another instance they have access to, not only a
  sandbox, for example to try it in production before it is released. That
  install is recorded against the operator, and the instance shows it as an
  operator's draft.

A plugin installed directly is not in any registry: nobody else is offered
it, it has no release history, and it is replaced by installing it again.

### The Passport registry

The Passport registry is the `v2` branch of `libatomic/passport-actions`.

```
plugins/<id>/…                    each plugin's source, as last released
releases/<id>/<version>.json      the built package of each release
index.json                        every plugin and version
docs/                             this guide and the reference
```

`plugins/`, `releases/` and `index.json` are written **only by the back
office, at release**. Never commit to them by hand, and never let Claude or
Scout write them. Work reaches the registry by being pushed for review from
Passport Studio and released from there or from the back office
([chapter 10](10-testing-review-release.md)).

To work on a plugin that is already released, use "Get from the registry" in
Passport Studio; it copies the released source into your workspace.
