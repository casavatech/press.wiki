# Press Log Server & Analytics Configuration Guide

You asked to understand how the log server works for workload analytics (specifically the [daily_usage](file:///workspace/development/frappe-bench/apps/press/press/api/analytics.py#838-863) API) and how to configure it in the Frappe Press application.

## 1. How the [daily_usage](file:///workspace/development/frappe-bench/apps/press/press/api/analytics.py#838-863) API Works

When the API endpoint `https://cloud.finnet.app/api/method/press.api.analytics.daily_usage` is called, it triggers the [daily_usage(name, timezone)](file:///workspace/development/frappe-bench/apps/press/press/api/analytics.py#838-863) method in [press/api/analytics.py](file:///workspace/development/frappe-bench/apps/press/press/api/analytics.py). 

Here is what the code does behind the scenes:
1. **Timeframe Calculation:** It defines a [timespan](file:///workspace/development/frappe-bench/apps/press/press/api/analytics.py#120-136) of 7 days and a [timegrain](file:///workspace/development/frappe-bench/apps/press/press/api/analytics.py#120-136) of 1 day (24 hours).
2. **Data Fetching:** It passes these into an internal [get_usage](file:///workspace/development/frappe-bench/apps/press/press/api/analytics.py#1197-1260) function which is responsible for pulling metric data.
3. **Plan Context:** It also fetches the target site's plan limits to return a comparison of current usage against the `plan_limit`.

## 2. How the Log Server is Queried ([get_usage](file:///workspace/development/frappe-bench/apps/press/press/api/analytics.py#1197-1260) and Elasticsearch)

The [get_usage](file:///workspace/development/frappe-bench/apps/press/press/api/analytics.py#1197-1260) function actively interacts with your **Log Server**. Here's the play-by-play:
- **Authentication & Endpoint definition:** The app looks up the configured `log_server` name within the **Press Settings** doctype. It then gets the Kibana password associated with that target **Log Server** document.
- **Elasticsearch query:** The Frappe server constructs an Elasticsearch query via a `POST` request to `https://<log_server_hostname>/elasticsearch/filebeat-*/_search`.
- **Query Structure:** The query is aggregating Frappe log data using Filebeat indices (`filebeat-*`). Specifically, the query filters for `json.site == site_name` and `json.transaction_type == "request"`.
- **Aggregations:** It groups data by `@timestamp` using a `date_histogram` spaced by the 24-hour [timegrain](file:///workspace/development/frappe-bench/apps/press/press/api/analytics.py#120-136). For each day, it pulls the [sum](file:///workspace/development/frappe-bench/apps/press/press/api/analytics.py#344-346) of `json.duration` and the `max` of `json.request.counter` (requests served).

## 3. How to Configure the Log Server in Press

Based on the code structure and Doctypes (`Log Server` and `Press Settings`), configuring the Log Server involves taking the following steps within the Frappe interface:

### Step A: Define the Log Server Document
1. Navigate to the **Log Server** list in Frappe (search for "Log Server" in the global search bar).
2. Create a new Log Server record. Fill in the following mandatory details:
    - **Hostname**: The hostname of your log server (e.g. `logserver.finnet.app`).
    - **IP / Private IP**: Provide the IPs for networking.
    - **Kibana Password**: (Found under the Kibana section). Make sure you supply a password, as the analytics API uses this to authenticate as `frappe:<kibana_password>` when hitting the Elasticsearch endpoint.
3. Depending on your setup, Press has an internal Ansible playbook (`log.yml`) that can automatically deploy the Elastic Stack on the server when creating a new Log Server (this provisions Elasticsearch and Kibana with certificates). 

### Step B: Tell Press to use this Log Server
1. Navigate to **Press Settings** in Frappe.
2. Go to the **Infrastructure** tab.
3. Expand the **Monitoring** section.
4. Set the **Log Server** field to the Log Server document you just created.
5. Save the settings.

### Step C: Application Servers (Sending Logs)
For the `filebeat-*` index to contain data, your application servers running the sites need to have **Filebeat** configured to stream standard request logs into this Elasticsearch instance. 

* The logs expected must be structured as JSON containing specific fields standard to Frappe's request logs: `json.site`, `json.transaction_type="request"`, `json.duration`, and `json.request.counter`.
* By default, Press sets up Filebeat on the worker nodes during configuration (`frappe.db.get_value` for site lookups) to route these properties accordingly to the designated Log Server.
