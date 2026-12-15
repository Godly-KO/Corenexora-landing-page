# Nexora holding website

Responsive static holding website for [corenexora.com](https://corenexora.com).

## Pages
- `/` — Landing page
- `/platform/` — Planned platform areas
- `/how-it-works/` — Cross-module workflow concept and shared platform architecture
- `/nexora-core/`, `/business-management/`, `/people-management/`, `/manufacturing/`, `/intelligence/` — Product-area pages
- `/about/` — Company vision
- `/contact/` — General enquiries and RFQ intake
- `/thank-you/` — Post-submission confirmation
- `/privacy/` — Website and enquiry-form privacy notice
- `/terms/` — Preliminary website terms
- `/404.html` — Not found page

## Deploy with GitHub Pages
1. Merge this feature branch into `main`.
2. In repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`.
3. Keep the `CNAME` file and configure the domain DNS records as required by GitHub Pages.
4. Enable HTTPS after GitHub Pages verifies the domain.

## Contact / RFQ form
- The static website routes the Contact / RFQ form to FormSubmit at `https://formsubmit.co/pranay.darshale@corenexora.com`.
- **Required activation:** after deployment, submit one test enquiry and click the activation/confirmation link sent to the destination mailbox. FormSubmit does not deliver live enquiries until the recipient confirms the form endpoint.
- Keep reCAPTCHA enabled (default), retain the honeypot field and test the form from the deployed HTTPS domain.
- Successful browser redirection uses `/thank-you/`. Confirm both the notification email and visitor acknowledgement after activation.
- Submissions are emailed to the Nexora contact mailbox. This is an email-based intake workflow, not a CRM, ticketing queue or sales pipeline. For formal enquiry ownership, status tracking and SLA management, connect a CRM/helpdesk or a controlled spreadsheet/workflow later.
- FormSubmit states that it retains submissions for 30 days. See its [documentation](https://formsubmit.co/documentation). The privacy notice describes the current data collection and third-party processing.

## Technical notes
- Plain HTML, CSS and JavaScript; no build step or package manager required.
- Brand palette: saffron `#F59E0B`, charcoal `#171717`, slate `#262626`, neutral surfaces.
- Typography: Manrope headings and DM Sans body copy.
- Includes sitemap, robots.txt, SVG brand mark and favicon.
- Planned capabilities and cross-module workflows are described as architecture intent, not as proof that all modules or integrations are live.
- The website form is third-party processed; review the privacy notice and applicable legal obligations before production launch.
