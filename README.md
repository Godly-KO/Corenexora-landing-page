# Nexora holding website

Responsive static website for [corenexora.com](https://corenexora.com).

## Pages
- `/` — Landing page
- `/platform/`, `/how-it-works/` — Platform vision and cross-module workflow concept
- `/nexora-core/`, `/business-management/`, `/people-management/`, `/manufacturing/`, `/intelligence/` — Product-area pages
- `/pricing/` — Commercial approach; no prices published while licensing and packaging are being finalized
- `/trust/` — Trust and resources index
- `/security/` — Security principles and current limitations
- `/updates/` — Public product update and release information
- `/about/` — Company vision
- `/contact/` — General enquiries and RFQ intake
- `/privacy/`, `/terms/` — Preliminary website policies
- `/404.html` — Not found page

## Deploy with GitHub Pages
1. Merge the reviewed feature branch into `main`.
2. In repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`.
3. Keep the `CNAME` file and existing domain DNS records.
4. Confirm the Pages deployment succeeds, then verify HTTPS and all public routes.

## Contact / RFQ form
- The static website routes the Contact / RFQ form to FormSubmit at `https://formsubmit.co/pranay.darshale@corenexora.com`.
- After deployment, submit a test enquiry and click the activation/confirmation link sent to the destination mailbox before relying on delivery.
- Keep reCAPTCHA enabled (default), retain the honeypot field and test the form from the deployed HTTPS domain.
- Successful browser redirection uses `/thank-you/`. Confirm both the notification email and visitor acknowledgement after activation.
- Submissions are emailed to the Nexora contact mailbox. This is email-based intake, not a CRM, ticketing queue or sales pipeline.
- FormSubmit states that it retains submissions for 30 days. See its [documentation](https://formsubmit.co/documentation).

## Commercial, legal and security content
- No public prices are shown. Licensing, module packaging, implementation scope and support arrangements are not finalized.
- The privacy notice and website terms are preliminary and require appropriate legal review before commercial launch.
- The security page explicitly avoids claiming certifications, independent audits or controls that have not been verified.
- The updates page contains no fabricated releases; add dated entries only when milestones are verified.

## Technical notes
- Plain HTML, CSS and JavaScript; no build step or package manager required.
- Brand palette: saffron `#F59E0B`, charcoal `#171717`, slate `#262626`, neutral surfaces.
- Typography: Manrope headings and DM Sans body copy.
- Search favicon: official square PNG at `/public/brand/nexora-core/NEXORA_CORE_Brand_Assets/04_DIGITAL/FAVICONS/PNG/favicon-128.png`; web app icons use the official 192px and 512px PNG assets. SVG logos remain in use for on-page branding.
- Planned capabilities and cross-module workflows are described as architecture intent, not proof that all modules or integrations are live.
