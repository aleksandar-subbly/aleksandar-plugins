---
name: forms
description: Build forms that email submissions through Web3Forms. Use when the user asks for a contact, enquiry or feedback form, or a form whose submissions go to their email; or when a Web3Forms form fails to send.
---

# Web3Forms forms

## Steps

1. **Read the key.** The form reads its access key from `process.env.NEXT_PUBLIC_PLUGIN_WEB3FORMS__ACCESS_KEY`, never from a hard-coded string. If the variable is empty at runtime, the form shows a "This form is not set up yet" error and does not submit. Done when the form reads the key from env.

2. **Build the fields.** Include an `email` field whenever a reply is expected: Web3Forms uses it as the reply-to address. Give each input a visible label and the matching `type` and `required` attributes. Done when every field the user asked for is present and labelled.

3. **Add the honeypot.** Add a checkbox named `botcheck`, hidden with `display: none`, with `tabIndex={-1}` and `aria-hidden="true"`. Web3Forms rejects any submission where it is checked. Done when its value is sent with the payload.

4. **Submit from the browser.** The form is a client component (`'use client'`). On submit, `POST` JSON to `https://api.web3forms.com/submit` with `Content-Type: application/json` and `Accept: application/json`. The body holds every form field plus `access_key`, a `subject` naming the form and the store (for example "New message from the Acme contact form") and `from_name` set to the store name. Done when the request has this shape and comes from the browser.

5. **Handle the result.** Disable the submit button while the request runs. Read `success` from the JSON response. On success, clear the form and show a confirmation in place of the form or beside it. On failure, keep the visitor's input and show the error message: it is at `body.message` for a 400 and at `message` for a 429. On a network error or a 500, show a generic retry message. Done when the form has idle, sending, success and error states.

## Reference

- Always submit from the browser. Web3Forms accepts server-side calls (route handlers, server actions) only on a paid plan with the server's IP whitelisted, and the site's serverless hosting has no fixed IP. The access key is public by Web3Forms' design, so exposing it in the browser is expected.
- One access key sends to one inbox. A form that must reach another address needs another key.
- If submissions stop arriving, ask the user to check their Web3Forms dashboard for the monthly limit, and their spam folder, before you debug code.
- If spam gets through the honeypot, Web3Forms offers free hCaptcha: the user enables it in the Web3Forms dashboard, and the form adds the widget per the Web3Forms hCaptcha docs. Add it only when the user asks, because enabling it in the dashboard rejects forms that lack the widget.
