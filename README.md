# Coach RJ website

This is a static HTML and CSS site. There is no framework or content-management system.

## Edit page content

Each page lives in an `index.html` file:

- Home: `index.html`
- About: `about/index.html`
- Services: `services/index.html`
- Contact: `contact/index.html`
- Training questionnaire: `questionnaire/index.html`
- Work: `work/index.html`
- Blog: `blog/index.html`

Most text can be edited directly between the HTML tags. Site-wide styling lives in
`assets/styles.css`.

## Preview and build

```bash
npm run build
npx wrangler dev
```

`npm run build` copies the site into `dist/`, which Wrangler serves and deploys.

## Questionnaire

The questionnaire is displayed on this site and submits responses to the existing
Google Form. If the Google Form is replaced, update the form `action` and the
`entry.*` field names in `questionnaire/index.html`.

## Customer subscriptions (Stripe sandbox)

**Price sync paused during the move to live Stripe.** GitHub Actions ignores
`.github/workflows/stripe-sandbox.yml.disabled`. The sandbox setup below is
retained for reference. Before restoring automation, update the sandbox-only API
and URL checks, configure a separate live credential, and verify the live catalog,
checkout links, customer portal, and waiver flow in a manual run. Restore the
automatic triggers after that verification.

### Post-checkout waiver

Use a Cloudflare Worker to verify Stripe webhook signatures and call the Gmail API authorized by `coachrj.training@gmail.com` with the `gmail.send` scope. Store the Stripe webhook secret and Google OAuth credentials in Cloudflare secrets. Test in the Stripe sandbox before enabling the checkout acknowledgment. Filter to Coach RJ website Checkout Sessions using `metadata.website = coach-rj-website`. Use the Checkout Session ID to track delivery and suppress duplicates when `checkout.session.completed` reports a paid session or when `checkout.session.async_payment_succeeded` arrives for a delayed payment. Use the checkout customer email, attach the approved blank waiver, include the session ID as a purchase reference, and set Reply-To to `coachrj.training@gmail.com`. Skip subscription renewal events.

Use the subject **Action required before training — sign your Coach RJ waiver**. Ask the adult participant or the minor participant's parent or legal guardian to sign the applicable section and reply with the PDF attached. For team purchases, ask the buyer to return the applicable signed form for each participant. RJ matches replies to the purchase and saves the PDFs to a restricted Drive folder before starting training.

Return signed forms within one month of initial payment. For unresolved purchases at the deadline, RJ checks the inbox, stops future subscription billing in Stripe, refunds the initial payment, and archives any TeamBuildr calendar created for the purchase. Check the first renewal date while tracking pending forms so an unresolved subscription can be stopped before it renews.

After testing email delivery, configure the public Terms of Service URL in Stripe and set the GitHub Actions repository variable `WAIVER_TERMS_URL` to that same HTTPS URL. Run **Configure Stripe sandbox** and test an entire checkout, including the checkbox, confirmation page, email delivery, and reply. To remove the acknowledgment, clear the repository variable and remove the checkbox and custom text on existing managed links in Stripe.

The `/services/` page links to each service's description, where customers can
subscribe to that service through Stripe Payment Links. Prices on the Services
page and checkout options on each detail page come from the same synced catalog.
The **Manage subscription** link at the top of Services opens Stripe directly.
There is no standalone portal page; old `/portal/` links redirect to Services.
Existing subscriptions are managed through Stripe's hosted, email-verified customer
portal. Customers use their checkout email to log in; the site does not store
passwords, card details, or customer records. The portal supports payment method
updates, invoices, and cancellation at the end of the billing period. Subscription
creation and billing are handled by Stripe; this site does not grant access to
TeamBuildr or provision coaching automatically.

### Initial setup

1. Keep `STRIPE_SANDBOX_SECRET_KEY` in GitHub Actions repository secrets.
   `STRIPE_SANDBOX_PRODUCT_ID` is no longer used and may be removed;
   `STRIPE_SANDBOX_PUBLIC_KEY` is not needed for hosted checkout.
2. Manage products and prices directly in the sandbox that belongs to this key.
   Every active product with an active, fixed, positive recurring price is synced.
   One-time, metered, tiered, and custom-amount prices are excluded. The sync never
   creates products/prices or guesses amounts from the Services page. To change a
   price in Stripe, add its replacement and archive the old price so both are not
   offered. These changes affect new purchases; existing subscriptions keep their
   current Stripe billing terms.
3. After merging to `main`, **Configure Stripe sandbox** runs daily at 10:17 UTC
   (5:17 a.m. Eastern standard time / 6:17 a.m. daylight time) and on changes to
   its script/workflow/tests. GitHub may delay scheduled runs.
   For an immediate refresh: open the repository's **Actions** tab, select
   **Configure Stripe sandbox**, click **Run workflow**, select **main**, then
   click **Run workflow**. It uses the same secret and sync as the daily run.
   GitHub can disable schedules in public repositories after 60 days without
   repository activity; re-enable the workflow in Actions if that happens.
4. Allow this workflow to write repository contents. It commits only the generated
   public checkout URLs, portal login URL, product names, service associations, and price display data to
   `assets/stripe-config.json`. If branch protection blocks the bot's push, allow
   this workflow through your normal repository policy or run the script locally
   with the secrets in environment variables and submit the public JSON via a PR.
5. The existing Cloudflare Git integration must deploy the resulting commit using
   `npm run build` as usual. No new Cloudflare credentials or backend are needed.
   The workflow itself does not deploy to Cloudflare.

The workflow creates a dedicated portal configuration and tags it and payment
links with `metadata.website=coach-rj-website`. Subsequent runs reuse those resources;
it does not change unrelated Stripe configurations or links. Archived products and
prices disappear from the website on the next sync, and the sync deactivates their
previously generated checkout links. Existing subscriptions remain unchanged.
An empty catalog still allows existing customers to log in and manage billing.
Only changed public data is committed, so unchanged daily runs do not trigger
unnecessary site deployments.

Until configuration is generated, billing actions remain hidden and the page
shows a contact fallback. GitHub secrets cannot be read from a local checkout.

### Service associations

The sync matches these current Stripe product names to the existing service pages:

| Service page | Stripe product names |
| --- | --- |
| Base Coaching | Base Training Plan, Base Coaching |
| Premium Coaching | Premium Coaching |
| Teams and Organizations | Team Training Plan, Team Pln, Team Plan, Teams and Organizations |

To preserve a match when renaming a Stripe product, set its product metadata key
`coach_rj_service` to `base-coaching`, `premium-coaching`, or
`teams-and-organization`. This explicit association takes priority over name
matching. Only exact known names are matched automatically. Unmatched products
remain in the synced catalog but are not attached to an unrelated service page.
If a service has multiple recurring prices, all appear on its description page;
the overview says **View subscription options** rather than choosing a billing
interval for the customer. If a product is unavailable, its detail page shows a
contact fallback and never substitutes another product's checkout link.

### Verification

For local Stripe validation, put `STRIPE_SANDBOX_SECRET_KEY` in a `.env` file and run:

```bash
node --env-file=.env scripts/sync-stripe.mjs
```

`.env` and `.env.*` are gitignored (except `.env.example`). This command creates or
reuses sandbox checkout and portal links and updates only the public configuration.

After checkout, Stripe automatically redirects customers to
`https://coach-rj.com/portal/thanks/`. The billing portal also includes a return
link to `https://coach-rj.com/services/#manage-subscription`. The thank-you page directs customers to
their confirmation email and billing portal for the actual payment status;
visiting it alone does not verify a payment or grant access to training.

To test the return page locally, run
`SITE_URL=http://localhost:8000 node --env-file=.env scripts/sync-stripe.mjs`.
This updates the shared sandbox links' return destination. Run the sync again
with `SITE_URL=https://coach-rj.com` to restore the deployed destination. Actions
defaults to `https://coach-rj.com`; set the repository variable `SITE_URL` to
override it if the site's domain changes.

Run `npm test` and `npm run build` locally. Tests mock Stripe and verify provisioning,
resource reuse, sandbox-only credentials, safe public output, URL validation,
pricing display, and unavailable states.

After the workflow and Cloudflare deployment succeed, visit `/services/`, choose a service, and complete
a subscription from its description page using Stripe's sandbox payment details.
Then use **Manage subscription** at the top of `/services/` with the same email. Verify invoices, a payment method change,
and end-of-period cancellation in Stripe. Sandbox email delivery can differ from
live mode; follow Stripe's sandbox login instructions. Never use a real card.

This integration intentionally accepts sandbox keys only and labels the page as
sandbox billing. Taking real subscriptions requires a separate live-mode setup
with live products, links, credentials, and updated page messaging.
