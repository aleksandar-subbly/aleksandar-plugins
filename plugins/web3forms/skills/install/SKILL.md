---
name: install
description: Finish setting up the Web3Forms plugin. Use in the setup chat, or when the user asks to connect the site's contact form to Web3Forms.
---

# Web3Forms setup

Goal: the site's contact page has a form whose submissions reach the merchant's inbox through Web3Forms. Run every step without asking the user for choices. Ask only when a step below says to. Load this plugin's `forms` skill now: it holds the build rules every step uses.

## 1. Check the key

Read `process.env.NEXT_PUBLIC_PLUGIN_WEB3FORMS__ACCESS_KEY`. If it is empty, tell the user to fill the Access key field in the Web3Forms plugin settings (they create a key for free at web3forms.com), and stop until they confirm it is saved. Done when the variable is set.

## 2. Find the contact form

Search the project for a contact page and a contact form:

- The contact page is the route the site links to as Contact, Contact us, Get in touch or similar, or a route path containing `contact`.
- A contact form is a `<form>` that collects a message from the visitor: a message or textarea field, usually with name and email. A form that only collects an email address (newsletter, waitlist, discount signup) is not a contact form. Search and login forms are not either.

Done when you know which of these three cases applies: a contact form exists, a contact page exists with no form, or no contact page exists. If several contact forms exist, all of them are in scope.

## 3. Wire or create

- **A contact form exists.** Keep its fields, markup, classes and visual design. Replace only its submit logic with the Web3Forms submit from the `forms` skill, and remove what it used before (a placeholder handler, `mailto:`, another form service or an unused server action) along with any env variable or dependency only that code used. Add the missing pieces the `forms` skill requires: the `botcheck` honeypot, an `email` field if absent, and the four submit states.
- **A contact page exists with no form.** Add a contact form to that page, with name, email and message fields, built by the `forms` skill and styled with the components and design tokens the site already uses.
- **No contact page exists.** Create the page at `/contact` using the site's layout, with a short heading and the contact form as above. Add a Contact link where the site lists its other secondary pages (usually the footer).

Done when every contact form in scope submits to Web3Forms and the project builds with no type or lint errors.

## 4. Report

Tell the user in a few lines what you did: which file holds the form, and whether you wired an existing form, added one, or created the contact page. Then ask them to send one test message from the preview and confirm it reached the inbox of the email address they used for the key. Done when the user confirms, or when you have fixed the cause of a failed test.
