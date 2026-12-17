# Pooja-Construction

## Quote form email setup

The quote forms use EmailJS. Open `js/script.js` and set `publicKey`, `serviceId`, and `templateId` in `EMAILJS_CONFIG`.

Create an EmailJS template that includes these variables:

- `to_email`
- `from_name`
- `from_email`
- `phone`
- `project_details`
- `reply_to`

Set the template recipient to `poojaconstruction@gmail.com`. Keep private secrets out of browser code; only the EmailJS public key is used here.