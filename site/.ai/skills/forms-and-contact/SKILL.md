---
name: forms-and-contact
description: Use before adding a contact, quote, booking, sign-up or newsletter form, anything a visitor submits, or a way for visitors to get in touch.
---

# Forms and contact on a static site

A static site has no server code: nothing on it can receive what a visitor submits, store it or send an email. A form posted to the site itself goes nowhere, and PHP or any other server script is never run.

## What works

- **Links that open the visitor's own app**: `mailto:` (with `?subject=` filled in), `tel:` with the number in international form, a WhatsApp or Messenger link. This is the default way to get in touch, and it needs nothing set up.
- **The service the user already uses**, when they name it: their booking page, their newsletter provider's sign-up form, their form service. Add exactly the embed or link they give you, say that visitors' answers go to that service, and tell them to check it is set up to reach them. Never pick a form service for them, and never paste a form action URL you have made up.
- **Forms that never leave the page**: a price calculator, a filter, a quiz that shows a result -- Alpine.js, with nothing sent anywhere.

## Never

- Never build a form whose submit does nothing, posts to the site, or only pretends to send ("Thank you!" with nothing behind it): a visitor's message would be lost and nobody would know.
- Never send what a visitor types anywhere the user did not name.
- When the user asks for a real contact form that emails them, say plainly that a static site cannot send one by itself, and offer the choices above. If they need submissions kept or emailed, a Simply Stack site can do it.

## Markup

A form taken from a service keeps that service's field names and action. Every field has a `<label for>`, the right `type` (`email`, `tel`) and `autocomplete`, and `required` where it is.
