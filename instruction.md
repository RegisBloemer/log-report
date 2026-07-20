Analyze the Apache-style access log at /app/access.log and write the result as a JSON object to /app/report.json.

Success criteria:

1. /app/report.json exists and contains a valid JSON object with the keys total_requests, unique_ips, and top_path.
2. total_requests is the number of non-empty request records in the access log.
3. unique_ips is the number of distinct client IP addresses in the access log.
4. top_path is the requested URL path that occurs most frequently.
