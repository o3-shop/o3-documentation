# Revocation button (§356a BGB)

German law (§356a BGB) requires a button with which a consumer can revoke a distance contract online. O3-Shop has this feature in the core, since 1.6.0. It is a footer link, a form, a confirmation by email and a list of all revocations in the admin.

:::{attention}
This page describes the function. It is not legal advice. Ask your lawyer which texts your shop needs.
:::

## Switch it on

Open *Customer Info*, *Revocation Settings*.

| Setting | Meaning |
|---|---|
| Show revocation form in the footer | The main switch. When it is on, the footer shows a link to the form (`?cl=revocation`). |
| Require login to access the revocation form | Only logged in customers see the link and reach the form. A visitor who is not logged in and opens the address is sent to the login. |
| Notify operator by email on each revocation | You get an email for each revocation. |
| Email recipient for revocation notifications | The address for these emails. |

Save. Rules:

- If *Notify operator* is on, the recipient must be a valid email address, or the save is refused. If you leave the field empty and the notification is on, the shop sends it to the order email address of the shop at run time, and writes a note in the [log](../Operation/Logging.md). Set the address explicitly.
- A new shop has the form switched on. In a shop that you updated from an earlier version, the feature is off until you switch it on.
- You cannot switch it on if something is missing: the active theme needs the page template and the email templates, and each active language needs the texts. The save is refused as a whole and lists every missing file and text with a hint. The same check runs when you activate a language or switch the theme while the form is on.

To check the same list on the command line:

```
php o3 template:check
```

## What the consumer sees

1. The link in the footer opens a form with the name, the order number or other identification of the contract, the email address and a free text field (optional). The fields start empty, also for a logged in customer.
2. One button, *Widerruf bestätigen*, sends the form. The click is the declaration. There is no second confirmation page.
3. The consumer sees a receipt page. An email with name, order identification, time of receipt and the submission number goes to the address from the form, in the language of the shop page they used.

The shop does not compare the entries with your orders. Every complete submission is accepted.

To show your own text above the form, edit the CMS page with the ident `o3_revocation_notice` (*Customer Info*, *CMS Pages*). If it is inactive or empty, nothing shows.

Against abuse, one IP address can fail at most 3 times in 60 seconds. After a successful revocation, the same address is blocked for 5 minutes.

## Handle the revocations

Open *Customer Info*, *Revocations*.

- The list shows the received time, name, order ID, email and a status. *Send failed* means that the shop could not hand the confirmation email to the mail server. It does not say that the email was delivered.
- Click a row to see the details. *Resend confirmation* tries to send the email again. If that works, the *send failed* mark goes away.
- *Delete record* removes one revocation for good, after a confirmation.

The shop never deletes a revocation by itself. Decide how long you keep them, and delete them by hand.

## If an email does not arrive

Check the mail settings of the shop (the SMTP server). Look in the [log](../Operation/Logging.md) for errors of the revocation feature. The list shows *Send failed* for each email that the mail server did not accept.
