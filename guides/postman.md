# Postman request replay

## Fastest path

```text
Find any existing Postman collection. Otherwise generate one importable curl command using the real local port, route, method and JSON field names for [case]. Use synthetic data and no real credentials. State the expected status and response fields or flag uncertainty.
```

1. Copy only the curl command.
2. In Postman choose Import, paste the command and select Import Without Saving if offered.
3. Check the URL points to the local service. Follow the local application logs.
4. Click Send. Note status, response body and time.
5. Keep the tab open. After the fix and any rebuild, click Send again with identical input. Also replay a control request.

## Manual setup

New → HTTP → choose method → enter URL. For JSON choose Body → raw → JSON. Check Content-Type is application/json. Click Send.

## If it fails

| Result | First check |
|---|---|
| Connection refused | VM, container readiness and host port |
| 404 or 405 | Route prefix and HTTP method |
| 400 or 415 | Body, JSON field names and Content-Type |
| 401 or 403 | Documented local authentication |
| 5xx | API and downstream logs for the same request |
| 200 with unexpected data | Compare source data with the serialized response |

[Postman curl import](https://learning.postman.com/v11/docs/getting-started/importing-and-exporting/importing-curl-commands)
