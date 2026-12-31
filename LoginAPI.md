# Login Risk Api
The Login Risk API from Sensfrx evaluates the risk of a login attempt. It helps identify potentially malicious or suspicious login activity and gives security teams the insights they need to take appropriate action.
## Request structure
- Endpoint: /v1/login
- Hostname: https://a.sensfrx.ai
- Method: POST
- Headers:
  - **Authorization**: Basic authentication. Base64-encode your credentials and send them as Basic <BASE64_ENCODED_CREDENTIALS>.
   - Content-Type: application/json
# Post Parameters
The table below describes the parameters that are passed during the post.
| **Parameter** | **Type** | **Description**
|---|---|---|
| `ev` | string | The event type. Must be `login_failed` or `login_succeeded`. |
| `uID` | string | A unique identifier for the user, supplied by your application. |
| `dID` | string | Device ID, encoded with detailed device information. Retrieve it using the pixel file included in the client-side SDK. See the [Client-side SDK guide](https://docs.sensfrx.ai/en/integration/client-side-sdk). |
| `uex` | object | User details. |
| `uex.email` | string | Email address of the user. |
| `uex.username` | string | Username of the user. |
| `h` | object | Header information. |
| `h.ip` | string | IP address of the user. |
| `h.ua` | string | User agent string. |
| `h.ho` | string | Hostname of the login page. |
| `h.rf` | string | Referrer URL. |
| `h.ac` | object | Accept header details. |
| `h.ac.a` | string | Accept types. |
| `h.ac.ae` | string | Accept encoding. |
| `h.ac.al` | string | Accept language. |
| `h.url` | string | URL of the login page. |
## Examples
**Event type: Login Succeeded**
```python
import requests

url = "https://a.sensfrx.ai/v1/login"

headers = {
    "Authorization": "Basic <BASE64_ENCODED_CREDENTIALS>",
    "Content-Type": "application/json"
}

data = {
    "ev": "login_succeeded",
    "uID": "15",
    "dID": "<DEVICE_ID_FROM_CLIENT_SDK>",
    "uex": {
        "email": "user@example.com",
        "username": "admin15"
    },
    "h": {
        "ip": "203.0.113.10",
        "ua": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/105.0.0.0 Safari/537.36",
        "ho": "demo.sensfrx.ai",
        "rf": "https://demo.sensfrx.ai/login.php",
        "ac": {
            "a": "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9",
            "ae": "gzip, deflate, br",
            "al": "en-US,en;q=0.9,hi;q=0.8,mr;q=0.7"
        },
        "url": "https://demo.sensfrx.ai/login.php"
    }
}

response = requests.post(url, headers=headers, json=data)

print(response.json())
```
**Event type: Login Failed**
 Send the same request body as for Login Succeeded, with ev set to login_failed:
```json
{
    "status": "allow",
    "severity": "low",
    "risk_score": 10,
    "shadow_mode": "0",
    "device": {
        "device_id": "<URL_ENCODED_DEVICE_ID>",
        "name": "Chrome on Windows 10",
        "ip": "203.0.113.10",
        "location": "Pune, MH, IN"
    },
    "message": "Login Request successfully reached."
}
```
### Response Fields
The table below describes what the API response is and what it describes: 

| Field | Type | Description |
|---|---|---|
| `status` | string | The recommended action for the login attempt: `allow`, `challenge`, or `deny`. |
| `severity` | string | The risk level: `low`, `medium`, `high`, or `critical`. |
| `risk_score` | integer | A numeric risk score ranging from 0 to 100. |
| `shadow_mode` | string | [CONFIRM: Describe what the values `0` and `1` mean.] |
| `device` | object | Contains information about the device. |
| `device.device_id` | string | The unique, URL-encoded identifier of the device. |
| `device.name` | string | The device name in the format `Browser on OS`. |
| `device.ip` | string | The IP address associated with the login attempt. |
| `device.location` | string | The geographical location in city, state, and country format. |
| `message` | string | A human-readable message describing the result of the request. |
### Status Values
The status value and what the application will do based on the status value.
| **Value** | **Meaning** |
|---|---|
| `allow` | Allow the user to log in. |
| `challenge` | The user shows suspicious activity. An alert is sent by email, or the user is asked to verify their identity or complete a challenge. |
| `deny` | The system blocks the login because the user's device appears to be compromised. Grant access only after the user verifies their identity through an approved verification method. |
### Severity Values
The severity value and the intended action behind it.
| **Value** | **Meaning** |
|---|---|
| `low` | Indicates a safe login that can be ignored. |
| `medium` | Indicates suspicious activity. Additional details are provided. |
| `high` | Indicates severe suspicious activity observed over an extended period. |
| `critical` | Indicates a critical issue. The user must complete a strict verification process before logging in. |
### Risk Score Ranges
The `risk_score` maps to the severity levels as shown below.

| **Risk Score** | **Risk Classification** |
|---|---|
| 0–30 | Low |
| 31–60 | Medium |
| 61–90 | High |
| 91–100 | Critical |



