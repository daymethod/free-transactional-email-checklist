# Free Transactional Email Checklist

A free email API tier is only production-ready after you verify the fine print. Use this checklist before wiring up receipts, resets or alerts:

- [ ] Monthly send cap **and** daily send cap
- [ ] Sandbox mode and recipient restrictions
- [ ] Custom sending domain with SPF, DKIM and DMARC authentication
- [ ] Verified sender / verified domain rules
- [ ] Bounce and complaint handling, with suppression-list access
- [ ] Templates and their limits
- [ ] Delivery logs and retention period
- [ ] API vs SMTP access on the free tier
- [ ] Quota-end behavior: pause, bill, restrict or delete

Send a test message, confirm authentication passes, and check that a bounce is suppressed before you depend on it.

More free-tier checklists from Day Method, shared daily on Telegram: https://t.me/day_method
