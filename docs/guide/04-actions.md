# 4. Actions

An action is one operation with declared inputs and outputs. A step runs an
action. The engine provides the **built-in** actions; a plugin adds its own
**plugin actions**, each made of steps.

## 4.1 Running an action

```yaml
- id: load
  action: user.get
  with:
    user_id: "${{ trigger.user_id }}"

- id: add
  action: campaign-monitor/subscriber.add@^1
  with:
    list_id: "${{ automation.settings.list_id }}"
    email: "${{ steps.load.outputs.user.login }}"
    name: "${{ steps.load.outputs.user.profile.name }}"
```

`with:` supplies the action's inputs. What the action returns is at
`steps.<id>.outputs`. All the other things a step can carry (`if`, `timeout`,
`on_error`, loops) are in [chapter 7](07-steps-and-expressions.md).

## 4.2 Built-in actions

Complete inputs and outputs for each are in
[reference/BUILTINS.md](../reference/BUILTINS.md). Every built-in has an
**effect class**, which says what kind of thing it does. The table is
generated from the engine (`passport-plugin reference`; do not edit it by
hand), weakest class first:

<!-- reference:begin effects -->
| Effect | Meaning | Loads a field's choices | Built-ins |
|---|---|---|---|
| `control` | Shapes the run and touches nothing. | yes | `log`, `set-output`, `sleep`, `transmute`, `vars.set`, `wait`, `workflow.exit`, `workflow.fail` |
| `read` | Reads Passport data. | yes | `application.get`, `article.get`, `asset.get`, `audience.get`, `audience.list`, `audience.view`, `category.list`, `credit.get`, `distribution.deliveries`, `distribution.get`, `distribution.render`, `entitlement.get`, `job.get`, `option.get`, `plan.get`, `plan.list`, `subscription.get`, `template.list`, `template.render`, `user.get` |
| `external` | Calls another system. | yes | `http.delete`, `http.get`, `http.patch`, `http.post`, `http.put` |
| `notify` | Sends a message to a person. | no | `sendmail`, `sendsms` |
| `write` | Creates or changes Passport data. | no | `asset.concat`, `asset.create`, `asset.update`, `asset.virtual`, `credit.invite.create`, `distribution.create`, `distribution.update`, `entitlement.create`, `entitlement.update`, `event.emit`, `feed.item.create`, `instance.cache.flush`, `job.create`, `user.audienceRefresh`, `user.create`, `user.feed.invalidate`, `user.update`, `workflow.run` |
| `destructive` | Removes Passport data. | no | `asset.delete`, `entitlement.delete` |
<!-- reference:end effects -->

A **plugin action's** effect is worked out from its steps: the strongest of
them, in the order `control`, `read`, `external`, `notify`, `write`,
`destructive`. An action that only calls `http.get` is `external`; one that
also calls `user.update` is `write`.

A plugin may use every built-in. The effect class is used in four places:
the registry shows what a plugin does ("sends email, calls api.example.com");
a form's [loaded choices](02-field-schema.md#28-choices-loaded-from-an-action)
may only run actions of the classes the table marks, nothing that notifies,
writes or removes; a channel's `preview` and `status` flows are held to the
same three classes ([6.5.3](06-channels.md#653-what-a-flow-may-do)); and
automations that publishers
write themselves are limited to a subset (see the Passport Automations
Guide). Apart from those two flows, none of these limits apply to a
plugin's own automations and channels.

The ones you will use most:

| Need | Action | Notes |
|---|---|---|
| Call a vendor's API | `http.*` | Hosts must be in `allowed_hosts`, at a public address, on port 80 or 443; a redirect is followed only to another allowed host, and without the step's headers ([1.2](01-project-and-manifest.md#where-http-may-connect)). `retries` is total attempts. A non-2xx status fails the step unless listed in `expect_status` |
| Save a file a vendor returns | `http.*` with `response_asset` | See [chapter 9](09-files-and-binary.md) |
| Look up the member an event is about | `user.get` | |
| Read the distribution being published | `distribution.get` | |
| Render the body for a channel | `distribution.render` | `as_audience: true` renders once as a member of the distribution's audience and of every audience ranked below it |
| Keep a file for some audiences only, or one file per audience | `audiences` on the step that creates the asset; `asset.virtual` | See [9.7](09-files-and-binary.md#97-protected-and-virtual-assets) |
| Act on what a per-member channel sent, member by member | `distribution.deliveries` | In the `update`, `delete` or `status` flow of a `per_member` channel ([6.5.9](06-channels.md#659-per-member-channels)) |
| Keep something of the channel's own on a distribution | `distribution.update` | Only `context`, and it **replaces** the map: merge the old keys back in. Not for the remote id or link: a flow returns those ([6.5.10](06-channels.md#6510-what-passport-keeps)) |
| Stop early, successfully | `workflow.exit` | |
| Stop as failed, with a reason the publisher sees | `workflow.fail` | Not caught by `on_error` or `continue-on-error` |
| Keep a value for later steps | `set-output`, `vars.set` | |

## 4.3 A plugin action

Write an action when the same vendor call, or the same few steps, is needed
in more than one place, or when a call deserves a name and a contract. The
usual shape of an integration is one action per API method the plugin uses,
and automations and channels that call them.

```yaml
# actions/subscriber.add.yaml  (from plugins/campaign-monitor)
name: subscriber.add
version: 1.0.1
title: Add a subscriber
description: Adds an address to a Campaign Monitor list, or updates it if it is already there.
inputs:
  type: object
  required: [list_id, email]
  properties:
    list_id:
      type: string
      title: List
      description: The Campaign Monitor list id.
      pattern: "^[0-9a-f]{32}$"
    email:
      type: string
      format: email
      title: Email address
    name:
      type: string
      title: Name
      description: The subscriber's display name. Left out, the name is sent empty, as v1 did.
    custom_fields:
      type: array
      title: Custom fields
      description: Fields to set or clear on the subscriber.
      default: []
      items: { $ref: campaign-monitor/schemas/custom-field }
    resubscribe:
      type: boolean
      title: Resubscribe
      description: Make the address active again even if it unsubscribed before.
      default: true
    consent_to_track:
      type: string
      title: Consent to track
      description: Whether opens and clicks may be tracked for this subscriber.
      enum: ["yes", "no", "unchanged"]
      default: "yes"
      ui:
        labels: { "yes": "Yes", "no": "No", unchanged: Leave as it is }
outputs:
  type: object
  required: [email]
  properties:
    email: { type: string, format: email, title: Address added }
    created:
      type: boolean
      title: New subscriber
      description: False when Campaign Monitor answered that the address was already on the list.
returns:
  email: "${{ steps.add.outputs.body }}"
  created: "${{ steps.add.outputs.status == 201 }}"
steps:
  - id: add
    action: http.post
    with:
      url: "https://api.createsend.com/api/v3.3/subscribers/${{ inputs.list_id }}.json"
      headers:
        Authorization: "Basic ${{ base64Encode(secrets.api_key + ':x') }}"
        Content-Type: application/json
      body:
        EmailAddress: "${{ inputs.email }}"
        Name: "${{ inputs.name ?? '' }}"
        CustomFields: "${{ inputs.custom_fields }}"
        Resubscribe: "${{ inputs.resubscribe }}"
        ConsentToTrack: "${{ inputs.consent_to_track }}"
      expect_status: [200, 201]
```

| Key | Required | Meaning |
|---|---|---|
| `name` | yes | The action's name; equals the file name without `_N` and `.yaml` |
| `version` | yes | Semver ([1.3](01-project-and-manifest.md#13-versions)) |
| `title` | yes | Shown in the Toolbox |
| `description` | yes | One sentence: what it does. Shown in the Toolbox and the step's Properties |
| `help` | no | Longer guidance, Markdown |
| `icon`, `category` | no | Toolbox presentation. `icon` is a file in `assets/` or an https URL. `category` is any short text; actions with the same one are grouped together under the plugin |
| `inputs` | no | A [form schema](02-field-schema.md): what `with:` must supply |
| `outputs` | no | A data schema: what the action returns |
| `returns` | when there are `outputs` | One value per output, or a single expression for the whole result ([2.12](02-field-schema.md#212-outputs)) |
| `steps` | yes | What it does |
| `vars` | no | Starting values for `vars` inside the action |
| `requires` | no | [1.5](01-project-and-manifest.md#15-requires) |

## 4.4 How a plugin action runs

- **Its own scope.** Inside the action, `inputs` is the action's inputs,
  after defaults and validation. `steps`, `vars` and `outputs` are the
  action's own, empty at the start. The action cannot see the caller's steps
  or variables, and its step ids cannot collide with the caller's, so the
  same action can be used many times in one run.
- **What it shares with the caller:** `settings`, `secrets`, and the
  automation's or channel's own settings, `fields`, `distribution`,
  `article`, `published`, `trigger`, `user` and `instance`. These are copies: a `user.get`
  inside the action changes the action's `user`, not the caller's.
  An action meant to be used from *other* plugins should not read `settings`
  or `secrets`; take them as inputs ([1.6](01-project-and-manifest.md#16-depending-on-another-plugin)).
- **Inputs are checked.** `with:` is validated against `inputs`. Literal
  values are checked when the plugin is built; values from expressions are
  checked when the step runs ([rule 10](02-field-schema.md#211-rules-that-apply-to-every-form)).
- **Returns.** After the last step, each `returns` expression is evaluated
  and the result is checked against `outputs`. The caller gets exactly those
  values. An action with no `outputs` returns nothing, and reading
  `steps.<id>.outputs.<x>` of it, or an `<x>` it does not declare, is a check
  error. When `returns` is a single expression whose value is not a map, the
  caller reads it as `steps.<id>.outputs.result`.
- **Failure.** A step that fails inside the action, and is not handled inside
  it, fails the calling step with the same error. The caller handles it like
  any failed step (`on_error`, `continue-on-error`).
  `steps.<id>.error.detail` carries an HTTP error's status and body.
- **Actions may call actions**, to a depth of 8 (the action a step of the
  run calls is level 1). An action that calls itself is refused when the
  plugin is checked; a longer cycle is refused when it runs.
- **Not allowed inside an action:** `wait` (a run can only pause at its top
  level), and `workflow.exit` (use an `if:` to skip the remaining steps).
  `workflow.fail` is allowed and fails the whole run. In an automation or a
  flow of a channel or an extension, `workflow.exit` may be used anywhere,
  including inside a branch or a loop.
- **Called from a channel's flow**, the action runs as part of that flow.
  `trigger.action` names the flow, so one action can serve `publish` and
  `update`. Called from a `preview` or `status` flow it may run only
  `control`, `read` and `external` steps
  ([6.5.3](06-channels.md#653-what-a-flow-may-do)); an action that writes
  cannot be called from them at all, whatever branch it would take.
- **Timeout.** A `timeout:` on the calling step covers the whole action.

## 4.5 Writing a good action

- **Name it for what it does to the vendor's thing:** `subscriber.add`,
  `episode.create`, `lists.get`. Group with a dot.
- **One call, one action** is the usual grain. Compose them in automations.
- **Translate at the edge.** Take inputs in plain names (`email`) and build
  the vendor's body inside. Return plain names from `returns`. The vendor's
  shapes stay in the action and its schemas.
- **Declare what callers will read.** If automations need the new record's
  id, it is an output. Do not make callers reach into
  `steps.x.outputs.body…` of your HTTP call; they cannot.
- **Let failures fail.** Do not swallow an HTTP error to return
  `ok: false`. A failed step is something the caller can branch on, see in
  the run history, and retry.
- **Say which statuses are fine** with `expect_status`. A 404 on a delete is
  usually success.
- **Mark secret inputs** `secret: true`, so their values are masked in the
  run log.

## 4.6 Template functions

An action with a `function:` block can be called from a Passport template.
A publisher writes the plugin's namespace, a dot, and the function's name:

```
Read it here: {{ bitly.shortenURL .article.uri }}
```

It is not triggered and is not a run. Passport works it out while it renders
the template, with the plugin's settings and secrets, and puts what the
action returns where the call is.

```yaml
# plugin.yaml
namespace: bitly

# actions/shorten.yaml
name: shorten
version: 1.0.0
title: Shorten a link
description: Makes a short link for an address.
function:
  name: shortenURL
  args: [url]
  cache: 24h
  fallback: "${{ inputs.url }}"
inputs:
  type: object
  required: [url]
  properties:
    url: { type: string, title: Address, format: uri }
outputs: { type: string, title: The short link }
returns: "${{ steps.call.outputs.body.link }}"
steps:
  - id: call
    name: Ask Bitly for a short link
    action: http.post
    with: { … }
```

| Key | Required | Meaning |
|---|---|---|
| `name` | yes | What a template calls it, after the namespace. A letter, then letters, digits and `_`. Its own in the plugin |
| `args` | no | The action's inputs a template gives, in order. Every required input is listed. An input not listed keeps its default |
| `cache` | no | How long a result is kept, from `1m` to `720h`. `24h` when left out |
| `fallback` | no | What the call yields when it fails: an expression over `inputs` and `settings`, or a literal. Left out, a failed call fails the render |

The action is still an ordinary action: steps call it as before, and it is
tested as any action is ([10](10-testing-review-release.md)).

**Keep the work in its own action, and make the function a thin wrapper.**
Put the vendor call in an action named for what it does (`link.create`),
returning everything a caller might read (`link`, `id`). The function
(`shorten`, called as `shortenURL`) has one step that calls it and returns
the one value a template wants. Automations and other plugins then call
`bitly/link.create` and get the whole result, and what a template gets can
change without changing what steps rely on.

**What a template gets.** When `returns` is a single expression, its value.
When `returns` is a map, the map, read with a field:
`{{ (bitly.qrCode .article.uri).image }}`.

**What a template gives.** Arguments in the order of `args`, held to
`inputs` every time: a wrong type or a missing required argument fails the
call, and the fallback is not used for it.

**Only reads and calls out.** Every step is `control`, `read` or `external`,
directly and in any action it calls. A function that writes is refused by
the check. Rendering a template changes nothing in Passport.

**Kept results.** A result is kept by the function, its arguments and the
plugin's settings, for `cache`. An email that renders once for each member
calls the vendor once when the arguments are the same for everyone. Give
the function arguments that do not vary by member when you can.

**Limits.** These keep a template from flooding a vendor:

| Limit | Value |
|---|---|
| Time to answer | 5 seconds |
| Calls one render may make that are not already kept | 25 |
| Such calls a plugin may make in an hour, for one distribution | 1,000 |
| How long a failure is kept before the vendor is asked again | 1 minute |

Past a limit the call counts as failed: the fallback, or an error.

**When a call fails.** With a `fallback` the template gets it and the render
goes on. Without one the render fails and says which function and why; for
an email that member's message is not sent. Give a fallback whenever a
sensible one exists (the long address for a short link). Leave it out when
sending without the value would be wrong.

**Where it can be called.** In any template rendered for a site where the
plugin is installed: a distribution's title and body, and a template. Only
that site's plugins are looked in. A plugin that is switched off or missing
its settings counts as a failed call. Saving a template that names a
function no installed plugin has is refused.

**Also written as** `{{ plugin "bitly" "shortenURL" .article.uri }}`, which
is the same call.
