# CAPTCHA and cookie consent

Since 1.6.2 the shop has a CAPTCHA layer in the core. It protects forms against bots. The core brings no CAPTCHA service itself, so it has no external dependency. The service comes as a module, for example Google reCAPTCHA v2 and v3 in `o3-shop/recaptcha-module`. Any module can add another one. How to write one: see the developer documentation.

## Set it up

1. Install and activate a CAPTCHA module (for example `o3-shop/recaptcha-module`).
2. Open *Customer Info*, *CAPTCHA*.
3. Choose the *CAPTCHA provider* in the dropdown. The fields of that provider appear. *None (disabled)* switches the protection off.
4. Fill in the fields that the provider shows, usually a site key and a secret key.
5. Under *Protected forms* tick the forms to protect.
6. Save.

The forms you can protect:

- Contact form
- Newsletter form
- Recommend-a-product form
- Forgot-password form
- Registration form
- Price-alarm form
- Invite-a-friend form

## Consent of the visitor

Most CAPTCHA services load a script from a third party. Under GDPR a visitor may have to agree first. Choose what the shop does:

| *Consent mode* | Behavior |
|---|---|
| Always load (no consent gate) | The CAPTCHA always loads. Use it only for a provider that makes no third-party calls, or when your lawyer agrees. |
| Require consent, never auto-load | The CAPTCHA never loads by itself. The visitor sees a consent notice. |
| Load when the consent cookie allows it | The CAPTCHA loads when your cookie tool has stored the consent. |

A provider that makes no third-party calls can declare itself exempt from the consent gate. It then always loads.

For the cookie mode, enter:

- *Consent cookie name*, the name of the cookie that your consent tool sets.
- *Consent marker (substring)*, a text that the cookie holds when the visitor agreed to the category of the CAPTCHA.

The shop checks that the cookie contains the marker. Use a plain form like `marketing:true`; avoid quotes and the characters `<`, `>` and `&`. For Cookiebot the cookie is `CookieConsent` and the marker `marketing:true`. For other tools look at what the cookie holds. Some tools keep consent only in the browser and never in a cookie. Those cannot be used in this mode.

A visitor without consent cannot send a protected form. The shop blocks the submission and does not let it through, because a bot could skip the CAPTCHA otherwise. Tell your visitors, for example in the text of the consent banner.
