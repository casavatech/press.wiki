Perfect. Here is a practical FAQ you can reuse for this repo.

FAQ: Debug + Setup Commands for Press

Q1) How do I start from a clean shell for debugging?
A:
1. cd /home/press/frappe-bench
2. source env/bin/activate
3. bench version
4. bench --site casava.tech doctor

Q2) How do I tail runtime logs quickly?
A:
1. tail -f logs/frappe.log
2. tail -f logs/worker.log
3. tail -f logs/scheduler.log
4. rg -n "Traceback|ERROR|PermissionError|DoesNotExistError|ValidationError" logs

Q3) How do I inspect Product Trial issues (missing, unpublished, permission)?
A:
1. bench --site casava.tech console
2. In console:
   - frappe.db.exists("Product Trial", "erpnext")
   - frappe.db.get_value("Product Trial", "erpnext", ["name", "published", "release_group"], as_dict=True)
   - frappe.get_all("DocPerm", filters={"parent": "Product Trial"}, fields=["role", "read", "permlevel"])
3. If unpublished:
   - frappe.db.set_value("Product Trial", "erpnext", "published", 1)
   - frappe.db.commit()

Q4) How do I verify Product Trial Request / signup flow data?
A:
1. bench --site casava.tech console
2. In console:
   - frappe.get_all("Product Trial Request", filters={"product_trial": "erpnext"}, fields=["name", "team", "site", "status"], order_by="creation desc", limit=20)
   - frappe.get_all("Account Request", fields=["name", "email", "product_trial", "country"], order_by="creation desc", limit=20)

Q5) How do I trace where Not permitted is thrown in code?
A:
1. rg -n "Not permitted|published|def get_doc" apps/press/press/saas/doctype/product_trial
2. rg -n "doctype: 'Product Trial'" apps/press/dashboard/src/pages/signup

Q6) How do I debug App Source -> auto App Release creation and GitHub rate limits?
A:
1. rg -n "after_insert|on_update|create_release|poll_github|get_auth_headers|get_access_token" apps/press/press/press/doctype/app_source apps/press/press/api/github.py
2. bench --site casava.tech console
3. In console:
   - src = frappe.get_doc("App Source", "SRC-xxxx")
   - src.github_installation_id
   - frappe.db.get_single_value("Press Settings", "github_access_token")
   - src.create_release(force=True)

Q7) Is there any token-based workaround for GitHub API limit?
A:
Use one of these auth sources:
1. App Source github_installation_id (preferred)
2. Press Settings github_access_token (fallback)

Quick checks:
1. bench --site casava.tech console
2. frappe.db.get_single_value("Press Settings", "github_access_token")
3. frappe.get_all("App Source", fields=["name", "github_installation_id", "last_github_poll_failed"], filters={"enabled": 1}, limit=50)

Q8) How do I check bench update / deploy status?
A:
1. bench --site casava.tech console
2. In console:
   - frappe.get_all("Bench Update", fields=["name", "group", "candidate", "is_inplace_update", "creation"], order_by="creation desc", limit=20)
   - frappe.get_all("Deploy Candidate Build", fields=["name", "group", "status", "creation"], order_by="creation desc", limit=20)
   - frappe.get_all("Agent Job", filters={"job_type": ["in", ["New Bench", "Update Bench In Place"]]}, fields=["name", "bench", "status", "creation"], order_by="creation desc", limit=50)

Q9) How do I verify whether update in place is possible?
A:
1. rg -n "canUpdateInPlace|update_inplace|deploy_and_update" apps/press/dashboard/src/components/group/UpdateReleaseGroupDialog.vue apps/press/press/api/bench.py apps/press/press/press/doctype/bench_update/bench_update.py

Q10) How do I check the NAT security group port bug quickly?
A:
1. rg -n "FromPort\": 995|ToPort\": 993|create_nat_security_group" apps/press/press/press/doctype/cluster/cluster.py

Q11) How do I inspect site creation grouping logic (ReleaseGroupApp etc.)?
A:
1. rg -n "ReleaseGroupApp|get_group_for_new_site_and_set_localisation_app|create_site_on_private_bench|_get_existing_bench_group_for_dedicated_server" apps/press/press/api/site.py

Q12) How do I run focused tests for this area?
A:
1. cd /home/press/frappe-bench
2. bench --site casava.tech run-tests --app press --module press.api.tests.test_bench
3. bench --site casava.tech run-tests --app press --module press.api.tests.test_site
4. bench --site casava.tech run-tests --app press --module press.press.doctype.app_source.test_app_source

If you want, I can convert this into a markdown file at docs/debug-faq.md inside the repo so your team can reuse it directly.