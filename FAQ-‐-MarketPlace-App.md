**FAQ: Localisation app not available for version 99**

1. What does this error actually mean?
- The site-creation flow could not find any public, enabled Release Group for the requested Frappe version that also contains the mapped localisation app.
- The lookup happens in site.py.

2. Why does it say version 99 even when I sent Version 15?
- The error text is hardcoded with 99, so it is misleading.
- See site.py.

3. What gets checked by the code?
- Country to localisation app mapping from Marketplace Localisation App.
- Public and enabled Release Groups.
- Version match with the incoming payload.
- Release Group App rows containing that localisation app.
- Optional restrictions from Site Plan Release Group.

4. My payload was correct. Why did it still fail?
- Your payload had Version 15 and bench-0001, but no Release Group App mapping existed for india-compliance in eligible groups.
- So the query returned no groups and raised the exception.

5. Quick debug commands for bench --site casava.tech console
```python
country = "India"
version = "Version 15"

localisation_app = frappe.db.get_value(
    "Marketplace Localisation App",
    {"country": country},
    "marketplace_app",
)
print("localisation_app:", localisation_app)

restricted = frappe.db.get_all(
    "Site Plan Release Group",
    pluck="release_group",
    filters={"parenttype": "Site Plan", "parentfield": "release_groups"},
)
print("restricted:", restricted)

candidate_groups = frappe.get_all(
    "Release Group",
    pluck="name",
    filters={
        "public": 1,
        "enabled": 1,
        "version": version,
        "name": ["not in", restricted or [""]],
    },
)
print("candidate_groups:", candidate_groups)

matched_groups = frappe.get_all(
    "Release Group App",
    pluck="parent",
    filters={"parent": ["in", candidate_groups or [""]], "app": localisation_app},
)
print("matched_groups:", matched_groups)
```

6. How do I check if marketplace version/source exists?
```python
app = "india-compliance"
version = "Version 15"

print(frappe.get_all(
    "Marketplace App",
    filters={"app": app},
    fields=["name", "app", "status"],
))

print(frappe.get_all(
    "Marketplace App Version",
    filters={"parent": app, "version": version},
    fields=["name", "parent", "version", "source"],
))
```

7. What was the specific issue in your case?
- Name mismatch.
- The app identifier used in ERPNext localisation mapping did not match the app identifier used in the app list/source list.
- Because of this mismatch, Release Group App and source resolution could not connect the same app across:
1. Marketplace App name/app
2. Marketplace Localisation App.marketplace_app
3. App/source entries used by release groups

8. What is the fix for your case?
- Standardize one exact app key everywhere.
- Ensure the same value is used in:
1. Marketplace Localisation App.marketplace_app
2. Marketplace App.app (and related version/source records)
3. Release Group App.app
4. Any app list/source configuration used for provisioning

9. How do I prevent this again?
- Add a data validation check before site creation to ensure localisation app exists in Release Group App for selected version/group.
- Replace the hardcoded 99 with site.get("version") in the thrown message so future debugging is immediate.
