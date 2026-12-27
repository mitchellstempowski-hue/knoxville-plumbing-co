# Knoxville Plumbing Co — knoxvilleplumbingco.com

Static lead-gen site for Knoxville, TN plumbing (rank & rent). Zero-dependency HTML/CSS/JS. Cloned from the site-01 template and fully re-localized.

- **Phone: (865) 205-0946 (CallRail)** — tel:+18652050946, JSON-LD "+1-865-205-0946". Added Dec 27, 2026 when Mitchell lifted the earlier form-only rule. Header click-to-call, sticky call bar, and footer carry the number on every page; the quote form remains on every page as well.
- Quote form posts JSON to the mailer at https://vellops.com/quote-knoxville.php (hosted on Hostinger; source in this repo as quote-knoxville.php). Fields: name, phone, service, details + company honeypot.
- Honesty rules: no fabricated reviews/testimonials, no invented address or license claims; the site is a referral service and says so in the footer.
- Deploy: GitHub Pages. Push to main, then verify every changed URL live. Preserve the CNAME file.
