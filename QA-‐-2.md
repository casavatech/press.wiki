# Press Chat Session Notes (2026-03-25)

This document summarizes all major questions, scenarios, and conclusions discussed in today’s chat session.

## 1) Missing dn error in run_doc_method

Question:
- Why did run_doc_method fail with missing required argument dn?

Conclusion:
- The API method requires dt, dn, method, and optional args.
- The payload did not include dn (document name), so the call failed before executing the document method.

Key file:
- frappe-bench/apps/press/press/api/client.py

## 2) No permission for Product Trial

Question:
- Why did Product Trial related call fail with a permission error?

Conclusion:
- The dashboard wrapper checks both doctype-level permissions and document-level access for the current team/user context.
- If the user/team does not have access to that Product Trial document, the method call is rejected.

Key files:
- frappe-bench/apps/press/press/api/client.py
- frappe-bench/apps/press/press/press/doctype/team/team.py

## 3) Automated billing setup and Razorpay support

Question:
- How is automated billing set up?
- Can Razorpay be used for that?

Conclusion:
- Automated billing in this stack is usage-record driven and invoice-finalization driven.
- Stripe recurring invoice collection is the main auto-collection flow for subscription-style charges.
- Razorpay is integrated for order and payment handling (for supported payment scenarios), but not the same recurring auto-charge path as Stripe in current flow.

Key files:
- frappe-bench/apps/press/press/press/doctype/subscription/subscription.py
- frappe-bench/apps/press/press/press/doctype/invoice/invoice.py
- frappe-bench/apps/press/press/api/billing.py
- frappe-bench/apps/press/press/utils/billing.py

## 4) Razorpay webhook URL and implementation location

Question:
- Where is the Razorpay webhook handler defined?

Conclusion:
- Webhook handling and signature verification are implemented in the Razorpay webhook log doctype module.
- Webhook secret is read from Press Settings and used for signature verification of incoming webhook payloads.

Key file:
- frappe-bench/apps/press/press/press/doctype/razorpay_webhook_log/razorpay_webhook_log.py

## 5) Razorpay Authentication failed traceback

Question:
- Where exactly did Razorpay authentication fail?

Conclusion:
- Failure occurs when calling Razorpay API operation (for example creating order), not while merely constructing the client object.
- Credentials are loaded from Press Settings through the billing utility helper.

Key files:
- frappe-bench/apps/press/press/api/billing.py
- frappe-bench/apps/press/press/utils/billing.py

## 6) Why local client initialization looked fine

Question:
- Why did creating Razorpay client in REPL seem okay?

Conclusion:
- Client object creation does not validate credentials immediately.
- Authentication is validated only when an API request is made.

Reference file:
- frappe-bench/env/lib/python3.11/site-packages/razorpay/client.py

## 7) Is Trial Plan behavior

Questions:
- What does Is Trial Plan do?
- Is only one trial plan allowed?
- What if plan is not trial and credits are zero?

Conclusion:
- Is Trial Plan is a plan-level flag used for trial-specific behavior and filtering.
- Multiple trial plans can exist.
- Trial period logic is not defined by Site Plan duration alone; trial duration is configured through Product Trial.trial_days in the onboarding/product-trial flow.

Key files:
- frappe-bench/apps/press/press/press/doctype/site_plan/site_plan.py
- frappe-bench/apps/press/press/saas/doctype/product_trial/product_trial.py
- frappe-bench/apps/press/press/press/doctype/site/site.py

## 8) Product Trial and onboarding flow

Questions:
- When does Product Trial flow trigger?
- What if onboarding is skipped?
- What if site is created directly outside Product Trial flow?

Conclusion:
- Product Trial Request create_site calls Product Trial setup logic and sets trial_end_date.
- If onboarding/product-trial path is skipped, direct site creation may not set trial_end_date in the same way.
- Team onboarding flags and payment mode affect routing and whether billing setup is enforced in onboarding.

Key files:
- frappe-bench/apps/press/press/saas/doctype/product_trial_request/product_trial_request.py
- frappe-bench/apps/press/press/saas/doctype/product_trial/product_trial.py
- frappe-bench/apps/press/press/press/doctype/team/team.py
- frappe-bench/apps/press/press/api/site.py

## 9) After 14-day trial: delete or not?

Question:
- If trial is 14 days and not upgraded, is site deleted immediately?

Conclusion:
- Not immediate delete at day 14.
- Trial-expired site goes through suspension path first.
- Archived later by scheduler if suspended long enough.

Key files:
- frappe-bench/apps/press/press/saas/doctype/product_trial/product_trial.json
- frappe-bench/apps/press/press/press/doctype/site/archive.py
- frappe-bench/apps/press/press/hooks.py

## 10) Unpaid invoice suspension and archive timeline

Question:
- If invoice is unpaid and site is suspended, does it get archived? By when?

Conclusion:
- Yes, non-trial suspended sites are archived by hourly archive job after suspended_days > 21.
- Suspension for unpaid invoices is triggered by scheduler (every 30 minutes), with rule logic that skips early days of month as coded.
- Practical archive time is usually around day 22+ after suspension, with possible delay due to backup prerequisites and batch limits.

Key files:
- frappe-bench/apps/press/press/press/doctype/team/suspend_sites.py
- frappe-bench/apps/press/press/press/doctype/site/site.py
- frappe-bench/apps/press/press/hooks.py

## 11) Can archived site be restored?

Question:
- Is archived site restorable?

Conclusion:
- No straightforward unarchive action was identified in normal site actions.
- Site restore methods are generally action-gated for active or broken site states.
- Archive cleanup removes domain/subdomain links and renames site to .archived; backup retention can reduce over time.
- Recovery is generally done by restoring backups into an appropriate site workflow, not by in-place unarchive of archived record.

Key files:
- frappe-bench/apps/press/press/press/doctype/site/site.py
- frappe-bench/apps/press/press/press/doctype/site/archive.py

## 12) Operational cautions captured from discussion

- Webhook secret is for webhook signature verification and does not replace API key/secret needed for outbound Razorpay API calls.
- API client initialization success does not prove credentials are valid.
- For trial lifecycle questions, separate these phases clearly:
  1) trial expiry,
  2) suspension,
  3) archive,
  4) backup cleanup.

## 13) Suggested checklist for future debugging

1. For method call failures, verify all required API parameters first (especially dn for run_doc_method).
2. For permission errors, verify both doctype and document access context.
3. For Razorpay errors, verify Press Settings credentials and then test with a real API call (not only client creation).
4. For lifecycle timing, verify scheduler hooks and day-based conditions in the worker functions.
5. Before assuming hard delete, check archive/cleanup pipeline and backup retention flow.
