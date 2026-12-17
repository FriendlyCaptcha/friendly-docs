---
unlisted: true
title: eRecht24 Partner Integration
description: How eRecht24 customers activate a Friendly Captcha account through a signed link.
---

import Tabs from "@theme/Tabs";
import TabItem from "@theme/TabItem";

# eRecht24 Partner Integration

## Overview

eRecht24 customers can activate Friendly Captcha for each of their eRecht24 projects from their eRecht24 dashboard. eRecht24 sends them to us with a signed link. The link tells us who the customer is and which project they are activating. Each project gets its own Friendly Captcha account with its own eRecht24 plan.

An eRecht24 customer maps to one Friendly Captcha login. All of their projects show up as separate accounts under that login.

On the eRecht24 side, the integration is one signed link. There are no API calls to us, and we handle everything after the customer clicks it.

## How it works

1. The customer clicks "Activate Friendly Captcha" on one of their projects in the eRecht24 dashboard.
2. eRecht24's server builds a link that names the customer and the project, and signs it.
3. The customer lands on a Friendly Captcha page that shows both logos, the project name and the email address from the link. They click "Activate".
4. We check the signature and email the customer.
   - If neither the customer nor the address has a Friendly Captcha login yet, the email contains a signup link. The signup form is prefilled with the customer's name, country, business name, billing email and billing address, and with the project name as the account name.
   - Otherwise the email contains a login link. If the customer has activated a project before, we send it to the address of their existing login, even if the link names a different one.
5. The customer follows the link in the email. Only then do we create the account, or sign them in, and attach the eRecht24 plan to the project's account.

![Sequence diagram. The customer clicks "Activate Friendly Captcha" in eRecht24. eRecht24 signs the link with its private key and sends the browser to it. The browser opens the activation page, and Friendly Captcha checks the signature with eRecht24's public key and shows the project and email address. The customer clicks Activate, Friendly Captcha emails a signup or login link, and the customer follows it. Friendly Captcha then creates the account and adds the eRecht24 Plan. eRecht24's server never calls ours.](./erecht24-flow.svg)

From then on that account shows "eRecht24 Plan" as the current plan, with the eRecht24 logo next to ours. The Help link in the dashboard sends the customer to eRecht24's support instead of ours.

We send the email because a link only proves that eRecht24 signed it. It does not prove that the person who clicked or opened it controls the mailbox. Nothing is created or changed until the emailed link is followed.

### What the customer sees

<details>
<summary>Screenshots of each step</summary>

After clicking the button in eRecht24, the customer lands on the activation page.

![Activation page with the Friendly Captcha and eRecht24 logos, the project name and email address from the link, and an Activate button](./erecht24-activate.png)

After clicking "Activate", the customer is asked to check their inbox.

![Confirmation page asking the customer to check their email](./erecht24-check-email.png)

A new customer then fills in the signup form. The email address is fixed to the one from the link. The other fields the link carries are prefilled, and the project name becomes the account name.

![Signup form with the email address from the link and a prefilled name](./erecht24-signup.png)

Once signed in, the dashboard shows the eRecht24 logo next to ours.

![Dashboard sidebar with both logos above the account name](./erecht24-dashboard.png)

</details>

## Integrating on the eRecht24 side

This part is written for the developers at eRecht24 who build the link.

### Assumptions we made

The integration relies on these assumptions about your customers, projects and support. Please tell us before launch if any of them don't match. The ones about IDs are the hardest to change once customers have activated.

- A `customer_id` identifies one eRecht24 customer. It never changes and is never given to a different customer. We link it to exactly one Friendly Captcha login.
- A customer can have several projects. A project is one website, and the customer pays for each project separately.
- A `project_id` is unique across all of eRecht24, not only within one customer. An ID is never reused after a project is deleted. We enforce this, so a link that names a known `project_id` under a different `customer_id` is refused.
- A project belongs to the same customer for its whole life. If you move a project to another customer, the new customer can't activate it. Our support team has to move it by hand. We don't notice the move on our own, so please tell us.
- The `customer_email` is the customer's address and is the same for all of their projects. If a link for a known customer names a different address, we still email the address of their existing login.
- Both IDs are opaque strings. We compare them exactly, so `prj_7302` and `PRJ_7302` are two different projects. Send them as JSON strings, even if they are numbers in your system.
- A project has one `domain` at a time. If a project moves to a new domain, the next link for it carries the new one.
- We send your customers to https://www.e-recht24.de/kontakt.html for support.

### The signing key

We create an Ed25519 key pair and give you the private key. You don't need to generate anything. We configure the matching public key on our side.

The private key is a base64 string of 64 bytes, the format libsodium uses for Ed25519 secret keys. Keep it on your servers. Never put it in frontend code or an app. Anyone who has it can create Friendly Captcha accounts on the eRecht24 plan.

<details>
<summary>Using your own key pair</summary>

You can also create your own key pair and send us only the public key. With OpenSSL:

```bash
openssl genpkey -algorithm ed25519 -out erecht24-partner-private.pem

# The public key we need: 32 raw bytes, base64 encoded
openssl pkey -in erecht24-partner-private.pem -pubout -outform DER | tail -c 32 | base64
```

Send us the base64 public key from the second command. It is 44 characters long and ends in `=`. The public key isn't secret. Someone who swaps it in transit could still sign links as eRecht24, so we confirm it with you over a second channel before we enable it.

In Node.js, load the PEM file with `createPrivateKey(readFileSync("erecht24-partner-private.pem"))` instead of the conversion in the example below.

In PHP, you can create the key pair with `sodium_crypto_sign_keypair()`. The public key to send us is then `base64_encode(sodium_crypto_sign_publickey($keypair))`.

</details>

### Build the payload

The payload is a JSON object with these fields:

| Field            | Required | Description                                                                                                                                                                                                       |
| ---------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `v`              | yes      | Always `1`.                                                                                                                                                                                                       |
| `partner`        | yes      | Always `"erecht24"`.                                                                                                                                                                                              |
| `customer_id`    | yes      | The customer's ID in your system. It must stay the same for the lifetime of the customer.                                                                                                                         |
| `project_id`     | yes      | The project's ID in your system. It must be unique across all customers and never be reused.                                                                                                                      |
| `project_name`   | no       | The project's name as the customer knows it. It becomes the name of the Friendly Captcha account. Without it, the customer names the account at signup, and later project accounts are called "eRecht24 project". |
| `domain`         | no       | The project's website, like `schmidt-webdesign.de`. We use it to show which website the eRecht24 plan covers.                                                                                                     |
| `customer_email` | yes      | The customer's email address. We send the activation email here, and a new login is created for this address.                                                                                                     |
| `customer_name`  | no       | The customer's name. Prefills the signup form.                                                                                                                                                                    |
| `country`        | no       | Two-letter ISO 3166 country code, like `DE`. Prefills the signup form, and is the country of the billing address.                                                                                                 |
| `billing_name`   | no       | The customer's business name, like `Schmidt Webdesign GmbH`. It goes on their invoices. Without it, invoices show the account name.                                                                               |
| `billing_email`  | no       | Where the customer's invoices go, like `rechnung@schmidt-webdesign.de`. Without it, invoices go to the address the customer signs in with.                                                                        |
| `address_line1`  | no       | The first line of the customer's billing address, like `Hauptstraße 1`.                                                                                                                                           |
| `address_line2`  | no       | A second line of the billing address.                                                                                                                                                                             |
| `postal_code`    | no       | The postal code of the billing address.                                                                                                                                                                           |
| `city`           | no       | The city of the billing address.                                                                                                                                                                                  |
| `state`          | no       | The state or province of the billing address. Only some countries need one, like the US, Canada and Italy.                                                                                                        |
| `iat`            | yes      | When the link was created, as a Unix timestamp in seconds.                                                                                                                                                        |
| `exp`            | yes      | When the link stops working, as a Unix timestamp in seconds. At most 30 days after `iat`.                                                                                                                         |

For example:

```json
{
  "v": 1,
  "partner": "erecht24",
  "customer_id": "cus_5001",
  "project_id": "prj_7302",
  "project_name": "Schmidt Webdesign",
  "domain": "schmidt-webdesign.de",
  "customer_email": "anna.schmidt@example.com",
  "customer_name": "Anna Schmidt",
  "country": "DE",
  "billing_name": "Schmidt Webdesign GmbH",
  "billing_email": "rechnung@schmidt-webdesign.de",
  "address_line1": "Hauptstraße 1",
  "postal_code": "10115",
  "city": "Berlin",
  "iat": 1796291067,
  "exp": 1796294667
}
```

Send `domain` as a hostname, without `https://` or a path. Subdomains are fine.

The business name, billing email and billing address prefill the signup form, where the customer can still change them. A customer who already has a Friendly Captcha login gets the new account without a form, so they go on it as you send them. Keep them within 128 characters for `billing_name`, 254 for `billing_email`, 200 for an address line, 20 for `postal_code`, and 100 for `city` and `state`.

Everything in the payload is readable by anyone who has the link. Put nothing in it that the customer shouldn't see.

### Sign it and build the link

1. Serialize the payload to JSON bytes.
2. Sign those exact bytes with Ed25519.
3. Encode the payload bytes and the 64-byte signature with base64url, without `=` padding.
4. Join the two with a `.` to get the token.
5. Put the token in the `partner_token` query parameter of `https://app.friendlycaptcha.eu/dashboard/activate`.

We verify the signature against the payload bytes exactly as they arrive. Key order, whitespace and escaping in the JSON don't matter, as long as the bytes you sign are the bytes you encode.

<Tabs>
<TabItem value="php" label="PHP" default>

The sodium extension uses the key we give you as it is, once it is base64 decoded.

```php
function base64url(string $bytes): string
{
    return rtrim(strtr(base64_encode($bytes), '+/', '-_'), '=');
}

function friendlyCaptchaActivationLink(array $customer, array $project, string $secretKey): string
{
    $now = time();
    $payload = json_encode([
        'v' => 1,
        'partner' => 'erecht24',
        'customer_id' => $customer['id'],
        'project_id' => $project['id'],
        'project_name' => $project['name'],
        'domain' => $project['domain'],
        'customer_email' => $customer['email'],
        'customer_name' => $customer['name'],
        'country' => $customer['country'],
        'billing_name' => $customer['billing_name'],
        'billing_email' => $customer['billing_email'],
        'address_line1' => $customer['address_line1'],
        'address_line2' => $customer['address_line2'],
        'postal_code' => $customer['postal_code'],
        'city' => $customer['city'],
        'state' => $customer['state'],
        'iat' => $now,
        'exp' => $now + 60 * 60,
    ], JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE);

    $signature = sodium_crypto_sign_detached($payload, $secretKey);
    $token = base64url($payload) . '.' . base64url($signature);

    return 'https://app.friendlycaptcha.eu/dashboard/activate?partner_token=' . $token;
}

$secretKey = base64_decode(getenv('FRIENDLY_CAPTCHA_PARTNER_KEY'));
```

</TabItem>
<TabItem value="node" label="Node.js">

```js
import { createPrivateKey, sign } from "node:crypto";

// The 64-byte key we give you, base64 encoded. Node needs the first 32 bytes
// (the seed) wrapped in a PKCS#8 header.
const secretKey = Buffer.from(
  process.env.FRIENDLY_CAPTCHA_PARTNER_KEY,
  "base64",
);
const privateKey = createPrivateKey({
  key: Buffer.concat([
    Buffer.from("302e020100300506032b657004220420", "hex"),
    secretKey.subarray(0, 32),
  ]),
  format: "der",
  type: "pkcs8",
});

export function friendlyCaptchaActivationLink(customer, project) {
  const now = Math.floor(Date.now() / 1000);
  const payload = Buffer.from(
    JSON.stringify({
      v: 1,
      partner: "erecht24",
      customer_id: customer.id,
      project_id: project.id,
      project_name: project.name,
      domain: project.domain,
      customer_email: customer.email,
      customer_name: customer.name,
      country: customer.country,
      billing_name: customer.billingName,
      billing_email: customer.billingEmail,
      address_line1: customer.addressLine1,
      address_line2: customer.addressLine2,
      postal_code: customer.postalCode,
      city: customer.city,
      state: customer.state,
      iat: now,
      exp: now + 60 * 60,
    }),
  );
  const signature = sign(null, payload, privateKey);
  const token = `${payload.toString("base64url")}.${signature.toString(
    "base64url",
  )}`;

  return `https://app.friendlycaptcha.eu/dashboard/activate?partner_token=${token}`;
}
```

</TabItem>
</Tabs>

### Link lifetime

A link works for anyone who has it until it expires. We recommend building it when the customer clicks the button and letting it expire after an hour. We reject links that are valid for more than 30 days, and links whose `iat` lies in the future. We allow 5 minutes of difference between your clock and ours, in either direction.

A leaked link can't do much. It only sends an email to the address inside it, or to the customer's existing login. We send at most 2 of these emails to one address every 3 minutes. Each `project_id` can be attached to one Friendly Captcha account at most.

### Rotating the key

We give you a new private key before the switch. While both keys are configured, we accept links signed by either one. Once all links signed by the old key have expired, we remove it. If you created your own key pair, send us the new public key instead.

## Errors the customer can see

| Situation                                                                                         | What the customer sees                                                                                                         |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| The link has expired                                                                              | "This activation link has expired. Go back to the dashboard you came from and start the activation again."                     |
| The link was changed, isn't signed with your key, or is missing a required field                  | "This activation link isn't valid. Go back to the dashboard you came from and start the activation again."                     |
| The integration is switched off on our side                                                       | "This partner is not available."                                                                                               |
| The address got more than 2 activation or login emails in 3 minutes                               | "Too many login emails sent to this address. Try again in a few minutes."                                                      |
| This `project_id` is already attached to an account the customer isn't in, or to another customer | "This eRecht24 project is already linked to a different Friendly Captcha account. Please contact eRecht24 support to move it." |
| The email address belongs to a Friendly Captcha login that is linked to a different `customer_id` | "This email address is already linked to a different eRecht24 customer account. Please contact eRecht24 support to change it." |

The last two usually mean a project moved between eRecht24 customers, or two eRecht24 customers share an email address. Only you know which customer the project or address belongs to. Please check that with the customer, then ask us to make the change. We don't move projects or change links when a customer asks us directly.

## Not covered yet

This version doesn't include:

- Ending a partnership, or syncing cancellations from eRecht24.
- Webhooks.
- Signing the customer in without an email.

Until then, a cancelled eRecht24 project keeps the eRecht24 plan until we remove it by hand. Moving a project to another customer is also a manual step on our side.

## What happens on our side

This section is mainly a reference for our own team. You don't need it to build the link.

<details>
<summary>How we verify the link and pick the account</summary>

When the activation page loads, we verify the link's signature, its expiry and its fields. The browser never decodes the link itself, since anyone can write an unsigned payload that claims to come from eRecht24.

When the customer clicks "Activate", we verify the link again and send the email. A new address gets a signup link. An address that already has an account gets a login link.

When the customer follows the emailed link, we link the eRecht24 customer to their Friendly Captcha login. Then we pick the account for the project.

- A new customer gets the account created at signup.
- A customer who already has a Friendly Captcha login gets a new account for the project. This holds even if they already use Friendly Captcha on another website. Their existing accounts stay as they are. The new account is named after `project_name`. If the link has no `project_name`, the account is called "eRecht24 project". Its invoices show the link's `billing_name` and billing address, and go to `billing_email`.
- A project that is already active brings the customer back to its account.

We store the link's `domain` on the project. A later link for the same project with a different domain replaces it. A link without a domain keeps the stored one. We plan to show it to the customer as the website their plan covers, next to the domains we see traffic from.

The project's account gets the eRecht24 plan.

Following the same link twice does nothing new. The customer is signed in to the project's account, and the plan is granted once.

</details>
