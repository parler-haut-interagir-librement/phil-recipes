# PHIL recipes

The Symfony Flex recipes of the PHIL packages (Proclaim Honestly, Interact Liberally). Until the packages have their
public launch, a site reads them from this repository; at the launch, the recipes are proposed to
[symfony/recipes-contrib](https://github.com/symfony/recipes-contrib), and this repository is no longer needed.

## Use it from a site

Add one line to the `composer.json` of the site, keeping the official recipes with `flex://defaults`:

```json
{
    "extra": {
        "symfony": {
            "endpoint": [
                "https://raw.githubusercontent.com/parler-haut-interagir-librement/phil-recipes/main/endpoint/index.json",
                "flex://defaults"
            ]
        }
    }
}
```

A `composer require` of a package listed here then applies its recipe.

| Package | Versions | What the recipe does |
|---|---|---|
| `phil/abandoned-cart-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_abandoned_cart.yaml`, turned off until the sender and the sending are given |
| `phil/accessibility-info-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_accessibility_info.yaml`, its options commented, and the routes of `config/routes/phil_accessibility_info.yaml` |
| `phil/accessibility-statement-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_accessibility_statement.yaml` and the routes of `config/routes/phil_accessibility_statement.yaml` |
| `phil/age-gate-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_age_gate.yaml`, its age brackets commented, and the route of the age form in `config/routes/phil_age_gate.yaml`, under `/age` |
| `phil/assessment-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_assessment.yaml` and the routes of `config/routes/phil_assessment.yaml`, under `/assessment` |
| `phil/audio-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_audio.yaml` |
| `phil/barcode-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_barcode.yaml`, with its defaults commented |
| `phil/booking-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_booking.yaml`, with the booking page on and an example appointment type commented, and the routes of `config/routes/phil_booking.yaml`, under `/booking` |
| `phil/calendar-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_calendar.yaml` and the routes of `config/routes/phil_calendar.yaml` |
| `phil/carpool-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_carpool.yaml`, with the daily purge 14 days after an event, and the routes of `config/routes/phil_carpool.yaml`, under `/carpool` |
| `phil/circuit-breaker-bundle` | 0.2 | Registers the bundle, writes `config/packages/phil_circuit_breaker.yaml`, with its options and an example circuit commented |
| `phil/classifieds-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_classifieds.yaml`, turned off until the application gives who blocked whom and the ages of its members |
| `phil/commerce-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_commerce.yaml` and the routes of `config/routes/phil_commerce.yaml` |
| `phil/commerce-consignment-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_commerce_consignment.yaml` |
| `phil/commerce-payment-plans-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_commerce_payment_plans.yaml`, its terms to write, an example commented |
| `phil/commerce-paypal-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_commerce_paypal.yaml`, its credentials and webhook id read from Symfony secrets, in the sandbox, manual capture commented |
| `phil/commerce-reports-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_commerce_reports.yaml` |
| `phil/commerce-storefront-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_commerce_storefront.yaml`, card payments and no tax zone yet, and the routes of `config/routes/phil_commerce_storefront.yaml`, under `/shop` |
| `phil/commerce-stripe-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_commerce_stripe.yaml`, its keys read from Symfony secrets and the terminal options commented |
| `phil/content-transfer-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_content_transfer.yaml`, with the import on, its target site to write and no source site yet |
| `phil/conversation-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_conversation.yaml` and the routes of `config/routes/phil_conversation.yaml`, and adds `PHIL_CONVERSATION_KEY` to `.env` |
| `phil/cors-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_cors.yaml`, and adds `CORS_ALLOW_ORIGIN` to `.env` |
| `phil/courses-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_courses.yaml` and the routes of `config/routes/phil_courses.yaml`, and adds `PHIL_COURSES_CONTENT_URL` and `PHIL_COURSES_HOME_PAGE` to `.env` |
| `phil/currency-display` | 0.1 | Registers the bundle, writes `config/packages/phil_currency_display.yaml` and the route of the currency menu in `config/routes/phil_currency_display.yaml` |
| `phil/data-table-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_data_table.yaml` and the routes of `config/routes/phil_data_table.yaml` |
| `phil/delegated-accounts-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_delegated_accounts.yaml`, the delegations and the acting accounts kept through Doctrine DBAL |
| `phil/digital-downloads-bundle` | 0.1, 0.2 | Registers the bundle, writes `config/packages/phil_digital_downloads.yaml`, with the catalog to write and the pages commented; from 0.2, with `public_origin` among them |
| `phil/document-import-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_document_import.yaml` |
| `phil/easy-read-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_easy_read.yaml` |
| `phil/elections-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_elections.yaml`, its managers and scrutineers commented |
| `phil/email-address-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_email_address.yaml` and the routes of `config/routes/phil_email_address.yaml` |
| `phil/email-templates-bundle` | 0.1, 0.4 | Registers the bundle, writes `config/packages/phil_email_templates.yaml`, the admin routes of `config/routes/phil_email_templates_admin.yaml`, and an `email_templates/` folder with its README; from 0.4, with the sender of commercial emails commented |
| `phil/embed-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_embed.yaml` and the routes of `config/routes/phil_embed.yaml`, and adds `EMBED_KEY` to `.env` |
| `phil/error-tracking-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_error_tracking.yaml` and the routes of `config/routes/phil_error_tracking.yaml` |
| `phil/faq-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_faq.yaml` and the routes of `config/routes/phil_faq.yaml` |
| `phil/feature-flags-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_feature_flags.yaml`, with the anonymous context and its other options commented |
| `phil/feed-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_feed.yaml` and the routes of `config/routes/phil_feed.yaml` |
| `phil/follow-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_follow.yaml` and the routes of `config/routes/phil_follow.yaml` |
| `phil/forms-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_forms.yaml` and the routes of `config/routes/phil_forms.yaml` |
| `phil/fraud-signals-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_fraud_signals.yaml`, which observes first, with country mismatches, card attempts and velocity on, and the IP and email domain lists commented |
| `phil/helpdesk-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_helpdesk.yaml` and the routes of `config/routes/phil_helpdesk.yaml` |
| `phil/identity-provider-apple-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_identity_provider_apple.yaml` and the routes of `config/routes/phil_identity_provider_apple.yaml`, and adds `APPLE_SERVICES_ID`, `APPLE_TEAM_ID` and `APPLE_KEY_ID` to `.env`, with the receiver of Apple's notifications, its required `audiences` and its two unlinking options commented |
| `phil/identity-provider-bundle` | 0.1, 0.3, 0.9 | Registers the bundle, writes `config/packages/phil_identity_provider.yaml` and the routes of `config/routes/phil_identity_provider.yaml`; from 0.3, with `public_origin` read from `APP_PUBLIC_ORIGIN`; from 0.9, without `secrets.allow_plaintext_secrets` in the test environment, an option that version removed |
| `phil/identity-provider-google` | 0.1 | Registers the bundle, writes `config/packages/phil_identity_provider_google.yaml` and the routes of `config/routes/phil_identity_provider_google.yaml`, and adds `GOOGLE_CLIENT_ID` to `.env` |
| `phil/inbound-mail-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_inbound_mail.yaml`, with the key `inbound-mail` and the KeyManagement client it needs, and its trusted servers and routes commented |
| `phil/incident-mode-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_incident_mode.yaml` and the routes of `config/routes/phil_incident_mode.yaml` |
| `phil/indexnow-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_indexnow.yaml`, turned off in dev and test, and the route of the key file in `config/routes/phil_indexnow.yaml`, and adds `INDEXNOW_KEY` to `.env` |
| `phil/legal-notices-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_legal_notices.yaml`, the routes of `config/routes/phil_legal_notices.yaml` and the legal notice and privacy policy to fill in `legal/`, in English and in French |
| `phil/library-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_library.yaml` and the routes of `config/routes/phil_library.yaml` |
| `phil/licensing-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_licensing.yaml` |
| `phil/live-stream-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_live_stream.yaml` with its two options |
| `phil/lodging-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_lodging.yaml`, its inventory and needs commented |
| `phil/lti-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_lti.yaml` and the routes of `config/routes/phil_lti.yaml`, and adds `LTI_MASTER_KEY` to `.env` |
| `phil/map-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_map.yaml` and the routes of `config/routes/phil_map.yaml` |
| `phil/mentions-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_mentions.yaml` and `src/Mentions/Members.php`, the member directory to fill |
| `phil/mcp-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_mcp.yaml`, the MCP server off and its writes unlisted until the site turns them on |
| `phil/mentoring-bundle` | 0.1 | Registers the bundle |
| `phil/moderation-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_moderation.yaml` and the routes of `config/routes/phil_moderation.yaml` |
| `phil/newsletter-archive-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_newsletter_archive.yaml` and the routes of `config/routes/phil_newsletter_archive.yaml` |
| `phil/newsletter-bundle` | 0.1, 0.5, 0.9 | Registers the bundle, writes `config/packages/phil_newsletter.yaml` and the routes of `config/routes/phil_newsletter.yaml`, and adds `NEWSLETTER_SECRET` to `.env`; from 0.9, with the DKIM selectors to name and the checks before sending turned off in dev and test |
| `phil/onboarding-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_onboarding.yaml` and the routes of `config/routes/phil_onboarding.yaml` |
| `phil/organizations-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_organizations.yaml`, and adds `ORGANIZATIONS_INVITATION_KEY` to `.env` |
| `phil/outbox-bundle` | 0.1, 0.2 | Registers the bundle, writes `config/packages/phil_outbox.yaml`; from 0.2, with `relay.unknown_type_grace` |
| `phil/ownership-transfer-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_ownership_transfer.yaml`, with the owners' service to write and the hourly expiry, and the routes of `config/routes/phil_ownership_transfer.yaml`, under `/transfers` |
| `phil/press-kit-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_press_kit.yaml` and the routes of `config/routes/phil_press_kit.yaml`, under `/press` |
| `phil/privacy-bundle` | 0.2 | Registers the bundle, writes `config/packages/phil_privacy.yaml`, with `public_origin` read from `APP_PUBLIC_ORIGIN` |
| `phil/pwa-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_pwa.yaml` and the routes of `config/routes/phil_pwa.yaml` |
| `phil/reactions-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_reactions.yaml`, the routes of `config/routes/phil_reactions.yaml` and `src/Reactions/CurrentMember.php`, the member service to fill |
| `phil/reservation-bundle` | 0.1 | Registers the bundle |
| `phil/reviews-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_reviews.yaml` and the routes of `config/routes/phil_reviews.yaml` |
| `phil/roadmap-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_roadmap.yaml`, its editors to name |
| `phil/saml-sp-bundle` | 0.1, 0.3 | Registers the bundle, writes `config/packages/phil_saml_sp.yaml` and the routes of `config/routes/phil_saml_sp.yaml`, and adds `SAML_SP_CERTIFICATE` and `SAML_SP_PRIVATE_KEY` to `.env`; from 0.3, with `public_origin` read from `APP_PUBLIC_ORIGIN` |
| `phil/scheduling-poll-bundle` | 0.1, 0.3, 0.4 | Registers the bundle, writes `config/packages/phil_scheduling_poll.yaml` and the routes of `config/routes/phil_scheduling_poll.yaml`, and adds `SCHEDULING_POLL_LINK_KEY` to `.env`; from 0.4, with the limit of the public page commented |
| `phil/search-console-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_search_console.yaml`, with an example property commented |
| `phil/secret-santa-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_secret_santa.yaml`, and adds `SECRET_SANTA_SECRET`, the sealing secret to set, to `.env` |
| `phil/secrets-rotation-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_secrets_rotation.yaml`, with no secret yet and an example commented |
| `phil/settings-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_settings.yaml` and the routes of `config/routes/phil_settings.yaml` |
| `phil/shifts-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_shifts.yaml` and the routes of `config/routes/phil_shifts.yaml` |
| `phil/short-link-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_short_link.yaml` and the routes of `config/routes/phil_short_link.yaml`, and adds `SHORT_LINK_HOST` and `SHORT_LINK_TARGET_HOST` to `.env` |
| `phil/sites-console-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_sites_console.yaml` and the routes of `config/routes/phil_sites_console.yaml` |
| `phil/slides-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_slides.yaml` and the routes of `config/routes/phil_slides.yaml` |
| `phil/sms-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_sms.yaml`, with its consent store and webhooks commented |
| `phil/status-page-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_status_page.yaml` and the routes of `config/routes/phil_status_page.yaml` |
| `phil/stockroom-bundle` | 0.1 | Registers the bundle and writes `config/packages/phil_stockroom.yaml` |
| `phil/survey-bundle` | 0.1, 0.4 | Registers the bundle, writes `config/packages/phil_survey.yaml` and the routes of `config/routes/phil_survey.yaml`; from 0.4, with the limit of the public form commented |
| `phil/tasks-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_tasks.yaml`, with its team policy commented |
| `phil/terms-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_terms.yaml`, the routes of `config/routes/phil_terms.yaml` and `src/Terms/CurrentMember.php` and `src/Terms/Members.php`, the member services to fill |
| `phil/timeline-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_timeline.yaml`, with its store and a first timeline commented |
| `phil/timezone-display-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_timezone_display.yaml`, the site's zone commented, and the route of `config/routes/phil_timezone_display.yaml`, under `/time-zone` |
| `phil/trust-levels-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_trust_levels.yaml`, with the daily evaluation by Symfony Scheduler, and adds `TRUST_PSEUDONYMS_KEY` to `.env` |
| `phil/user-blocks-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_user_blocks.yaml`, with the daily purge of what has ended and the settings page commented |
| `phil/user-secrets-bundle` | 0.1 | Registers the bundle and Symfony's KeyManagementBundle, writes `config/packages/phil_user_secrets.yaml` and `config/packages/key_management.yaml`, and adds `USER_SECRETS_KEY_2026` to `.env` |
| `phil/ux-css` | 0.1 | Writes `config/packages/phil_ux_css.yaml`, which maps `dist/` in AssetMapper as `phil-ux` |
| `phil/ux-easyadmin-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_ux_easy_admin.yaml` |
| `phil/verification-marks-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_verification_marks.yaml`, with the hourly rechecks, and the routes of `config/routes/phil_verification_marks.yaml`, under `/verification` |
| `phil/waitlist-bundle` | 0.1 | Registers the bundle |
| `phil/webmention-bundle` | 0.1 | Registers the bundle, writes `config/packages/phil_webmention.yaml`, with its hosts commented, and the route of `config/routes/phil_webmention.yaml` |
| `phil/workshops-bundle` | 0.1 | Registers the bundle |

## Layout

| Path | What it holds |
|---|---|
| `<vendor>/<package>/<version>/manifest.json` and its files | The sources of a recipe, in the shape of `symfony/recipes` |
| `endpoint/index.json` | The list of the recipes and the links Flex follows, `recipe_template` among them |
| `endpoint/<vendor>.<package>.<version>.json` | One recipe, its manifest and its files inlined |
| `repository.txt` | The GitHub repository, `owner/name`: the one value to change when it moves |
| `bin/build-endpoint.php` | Writes `endpoint/` and the address above from the sources and `repository.txt` |

## Change a recipe

Edit the sources, then write the endpoint again; nothing else in `endpoint/` is edited by hand.

```sh
php bin/build-endpoint.php
php bin/build-endpoint.php --check    # fails while endpoint/ or this file are out of date
```

Requires PHP 8.5 or later, with no package to install.

## License

MIT, see [LICENSE](LICENSE).
