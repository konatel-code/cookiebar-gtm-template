# Cookiebar – Google Tag Manager template

Cookie consent banner [Cookiebar](https://cookiebar.eu) for websites that use Google Tag Manager,
with **Google Consent Mode v2**.

The tag does three things:

1. It sets the **default consent** before any other tag fires. You can set it per region.
2. It applies the **visitor's stored choice** right away, from the first-party `cookiebar` cookie.
   Returning visitors are measured from the first hit, without waiting for the banner to load.
3. It **loads the Cookiebar banner** and passes every later choice to Google tags with
   `updateConsentState`.

## Setup

1. Add your website in the [Cookiebar administration](https://cookiebar.eu/admin). Copy the website
   name exactly as it is shown there (e.g. `example.com`).
2. In Google Tag Manager, open **Templates → Search Gallery** and add **Cookiebar – Cookie Consent**.
   Until the template is listed in the gallery, download [`template.tpl`](template.tpl) from this repository and
   import it: **Templates → Tag Templates → New → ⋮ (More actions) → Import**, then **Save**.
3. Create a new tag from the template:
   - **Website**: your website from step 1. Leave it empty to use the page's domain without `www.`.
   - **Default consent**: one row per region. If you leave the table empty, analytics and marketing
     are denied everywhere until the visitor chooses.
   - **Trigger**: **Consent Initialization – All Pages**.
4. Publish the container. Do not also add the Cookiebar `<script>` line to the page – the template
   loads the banner itself.

## Consent mapping

| Cookiebar category | Google consent types |
|---|---|
| Analytics | `analytics_storage` |
| Marketing | `ad_storage`, `ad_user_data`, `ad_personalization`, `personalization_storage` |
| Necessary | `functionality_storage`, `security_storage` (always granted) |

## Setting up your tags

On every page the banner pushes the custom event `cookiebar_consent` as soon as the visitor's choice
is known: right after the banner loads for a returning visitor, and right after the choice on the
first visit. The consent state in GTM is already updated when the event arrives. The data layer
variables `cookiebar.analytics` and `cookiebar.marketing` are `true` or `false`.

### Basic consent mode (default)

Tags must not fire before consent. Google tags inside the container are part of GTM, so the banner
cannot hold them back – set it up in each tag:

1. **Advanced Settings → Consent Settings → Require additional consent for tag to fire**:
   - `analytics_storage` for Google Analytics and other analytics tags (Microsoft Clarity, Hotjar);
   - `ad_storage` for Google Ads, Floodlight, Conversion Linker and other advertising tags
     (Meta Pixel, LinkedIn, TikTok).
2. Tags that run on page load (the Google tag, Conversion Linker, Meta Pixel base code): replace
   the trigger *Initialization* / *All Pages* with a **Custom Event** trigger `cookiebar_consent`
   with the condition `cookiebar.analytics` equals `true` (Data Layer Variable), or
   `cookiebar.marketing` equals `true` for advertising tags.
3. **Advanced Settings → Tag firing options → Once per page** for these tags, so that a changed
   choice does not count the page view twice.

Tags fired by visitor actions (clicks, form submissions, purchases) keep their triggers – the
consent check alone is enough.

### Advanced consent mode

Google tags keep their usual triggers (Google tag on *Initialization – All Pages*). Before consent
they send only cookieless pings, after consent full measurement. Set **Require additional consent**
on tags from other vendors as in basic mode.

## Scripts outside GTM

Scripts placed directly in the page HTML start loading before GTM. The template cannot block
them. Move them into GTM, or mark them for Cookiebar:

```html
<script type="text/plain" data-cookiebar="marketing" data-src="https://example.com/pixel.js"></script>
```

## Consent settings link

Add a link that lets visitors change their choice at any time, e.g. in the footer:

```html
<a href="#cookiebar" data-cookiebar-open>Cookie settings</a>
```

## Support

- Email: info@cookiebar.eu (first reply within one business day)
- Setup guide: https://cookiebar.eu/integracie/google-tag-manager?lang=en
- Google Consent Mode documentation: https://cookiebar.eu/google-consent-mode/dokumentacia?lang=en
- Bugs and feature requests: [GitHub issues](https://github.com/konatel-code/cookiebar-gtm-template/issues)

Cookiebar is operated by DAKA Soft s. r. o., Cintorínska 333/1, 900 43 Hamuliakovo, Slovakia.

## License

Apache License 2.0, see [LICENSE](LICENSE).
