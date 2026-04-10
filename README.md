# ICARUS Prestige Site

Netlify-ready workspace for the ICARUS Prestige website.

## Files

- `index.html` is the current website entry point.
- `success.html` is the booking confirmation page after a Netlify form submit.
- `netlify.toml` tells Netlify to publish this folder directly.

## Next steps

- Fix text encoding artifacts in `index.html`.
- Convert the existing JavaScript forms to Netlify Forms.
- Optionally move embedded base64 images into an `assets/` folder.

## Booking emails

The booking form is configured as a Netlify Form named `booking`.

After deploying this folder to Netlify:

1. Open the site in the Netlify dashboard.
2. Go to Forms.
3. Open the `booking` form.
4. Add an email notification to the address that should receive booking requests.
