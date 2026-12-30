# Notifications

Channels, routing rules, patron offers, the delivery log, each user's own notification settings and inbox, and one-click unsubscribe links.

Back to the [web API reference](README.md).

## `GET /unsubscribe/{token}`

Shows the page that asks the recipient to confirm turning this
notification type off at this address. It never changes anything, so a
link scanner opening it turns nothing off.

Access: anyone holding the link.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** none

### Parameters

- `token` (path) *string*, **required** — The token from the notification's unsubscribe link.

### Responses

- `200` — A confirmation page with an Unsubscribe button, or a neutral page when the link can't be used. Body: string (`text/html`)
- `429` — Too many links that could not be used came from this client; retry after `Retry-After` seconds. Body: [`LoginThrottled`](schemas.md#loginthrottled) (`application/json`)
  - `error` *string*, **required** — Always `too_many_requests`.
  - `message` *string*, **required** — Caller-facing explanation naming the wait.
  - `status` *integer (int32)*, **required** — Always 429 (duplicates the response status for clients). At least 0.
  - `retry_after_secs` *integer (int64)*, **required** — Seconds until this client may try again; the same value as `Retry-After`. At least 0.

### Example request

```console
$ curl 'http://127.0.0.1:8787/unsubscribe/<token>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/unsubscribe/<token>'
```

```python
import requests

response = requests.get("http://127.0.0.1:8787/unsubscribe/<token>")
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/unsubscribe/<token>");
console.log(response.status, await response.text());
```

```rust
let response = reqwest::get("http://127.0.0.1:8787/unsubscribe/<token>").await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: A confirmation page with an Unsubscribe button, or a neutral page when the link can't be used.

```html
string
```

Schema:

A `text/html` body: a string.

Status `429`: Too many links that could not be used came from this client; retry after `Retry-After` seconds.

```json
{
  "error": "too_many_requests",
  "message": "Too many failed login attempts. Try again in 45 seconds.",
  "retry_after_secs": 45,
  "status": 429
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of a 429 after too many failed sign-in attempts from one client.",
  "required": [
    "error",
    "message",
    "status",
    "retry_after_secs"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Always `too_many_requests`.",
      "example": "too_many_requests"
    },
    "message": {
      "type": "string",
      "description": "Caller-facing explanation naming the wait.",
      "example": "Too many failed login attempts. Try again in 45 seconds."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Always 429 (duplicates the response status for clients).",
      "example": 429,
      "minimum": 0
    },
    "retry_after_secs": {
      "type": "integer",
      "format": "int64",
      "description": "Seconds until this client may try again; the same value as `Retry-After`.",
      "example": 45,
      "minimum": 0
    }
  }
}
```

## `POST /unsubscribe/{token}`

Turns this notification type off at this address: the RFC 8058
one-click request a mail provider sends from its Unsubscribe button,
and the confirmation page's button.

With no saved choice for the type, the library's defaults minus this
address are saved as the patron's choice; otherwise the address leaves
the saved choice. Notifications of that type still waiting to go to
the address are dropped. Repeating it changes nothing more. The patron
can turn it back on in their settings.

Access: anyone holding the link.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** none

### Parameters

- `token` (path) *string*, **required** — The token from the notification's unsubscribe link.

### Request body

The RFC 8058 one-click request: the field `List-Unsubscribe` with the value `One-Click`, as a form or a multipart form.

`application/x-www-form-urlencoded`: [`OneClickForm`](schemas.md#oneclickform)

- `List-Unsubscribe` *string*, **required** — Always `One-Click`; any other value is refused. Matches `^One-Click$`.

`multipart/form-data`: [`OneClickForm`](schemas.md#oneclickform)

- `List-Unsubscribe` *string*, **required** — Always `One-Click`; any other value is refused. Matches `^One-Click$`.

### Responses

- `200` — The type is off at that address, or a neutral page when the link can't be used. Body: string (`text/html`)
- `400` — The body is not the one-click request. Body: string (`text/html`)
- `429` — Too many links that could not be used came from this client; retry after `Retry-After` seconds. Body: [`LoginThrottled`](schemas.md#loginthrottled) (`application/json`)
  - `error` *string*, **required** — Always `too_many_requests`.
  - `message` *string*, **required** — Caller-facing explanation naming the wait.
  - `status` *integer (int32)*, **required** — Always 429 (duplicates the response status for clients). At least 0.
  - `retry_after_secs` *integer (int64)*, **required** — Seconds until this client may try again; the same value as `Retry-After`. At least 0.
- `500` — The library could not be changed. Body: string (`text/html`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/unsubscribe/<token>' \
    -X POST \
    -d 'List-Unsubscribe=One-Click'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/unsubscribe/<token>' `
    -Method Post `
    -ContentType 'application/x-www-form-urlencoded' `
    -Body 'List-Unsubscribe=One-Click'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/unsubscribe/<token>",
    data={"List-Unsubscribe": "One-Click"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/unsubscribe/<token>", {
  method: "POST",
  body: new URLSearchParams("List-Unsubscribe=One-Click"),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/unsubscribe/<token>")
    .form(&[("List-Unsubscribe", "One-Click")])
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The type is off at that address, or a neutral page when the link can't be used.

```html
string
```

Schema:

A `text/html` body: a string.

Status `400`: The body is not the one-click request.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>400 Bad Request · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">400 · Bad Request</p>
  <h1>Bad Request</h1>
  <p>The request could not be understood.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: a string.

Status `429`: Too many links that could not be used came from this client; retry after `Retry-After` seconds.

```json
{
  "error": "too_many_requests",
  "message": "Too many failed login attempts. Try again in 45 seconds.",
  "retry_after_secs": 45,
  "status": 429
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of a 429 after too many failed sign-in attempts from one client.",
  "required": [
    "error",
    "message",
    "status",
    "retry_after_secs"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Always `too_many_requests`.",
      "example": "too_many_requests"
    },
    "message": {
      "type": "string",
      "description": "Caller-facing explanation naming the wait.",
      "example": "Too many failed login attempts. Try again in 45 seconds."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Always 429 (duplicates the response status for clients).",
      "example": 429,
      "minimum": 0
    },
    "retry_after_secs": {
      "type": "integer",
      "format": "int64",
      "description": "Seconds until this client may try again; the same value as `Retry-After`.",
      "example": 45,
      "minimum": 0
    }
  }
}
```

Status `500`: The library could not be changed.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>500 Internal Server Error · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">500 · Internal Server Error</p>
  <h1>Internal Server Error</h1>
  <p>Something went wrong on the Bookclerk daemon.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: a string.

## `GET /api/notifications/catalog`

Lists the notification types and the notifier instances the routing
screens pick from.

Types come from the host and from the `[[notifications.types]]` of the
plugins installed on this server; notifiers are the instances of
installed `notifier` plugins.

Access: the operator, an Owner or an Administrator.

**Access:** The operator, or a signed-in Owner or Administrator.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Responses

- `200` — The types and notifiers. Body: [`NotificationCatalog`](schemas.md#notificationcatalog) (`application/json`)
  - `types` *array of [`NotificationTypeJson`](schemas.md#notificationtypejson)*, **required** — Host types first, then plugin types by id.
  - `notifiers` *array of [`NotifierJson`](schemas.md#notifierjson)*, **required** — Notifier instances installed on this server.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/notifications/catalog' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/notifications/catalog' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/notifications/catalog",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/notifications/catalog", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/notifications/catalog")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The types and notifiers.

```json
{
  "types": [
    {
      "id": "ntfy_relay:sync_failed",
      "audience": "operational",
      "severity": "warning",
      "title": "Sync failed",
      "source": "ntfy_relay",
      "lowest_role": "member"
    }
  ],
  "notifiers": [
    {
      "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b",
      "plugin_key": "plugin:telegram",
      "name": "Telegram",
      "channel": false,
      "personal": true,
      "address_fields": [
        {
          "key": "chat_id",
          "label": "Chat id",
          "required": true,
          "secret": false
        }
      ],
      "account_mail": false,
      "delivery_reports": [
        "delivered",
        "bounced"
      ]
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "Everything the routing screens pick from.",
  "required": [
    "types",
    "notifiers"
  ],
  "properties": {
    "types": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One notification type a routing rule or a patron choice can name.",
        "required": [
          "id",
          "audience",
          "severity",
          "title",
          "source"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "Qualified id: a host type (`test`) or `<plugin id>:<type>`.",
            "example": "ntfy_relay:sync_failed"
          },
          "audience": {
            "type": "string",
            "description": "Who it is for: `operational` (routed to channels) or `patron`\n(offered to patrons).",
            "example": "operational"
          },
          "severity": {
            "type": "string",
            "description": "Default severity: `info`, `warning` or `critical`.",
            "example": "warning"
          },
          "title": {
            "type": "string",
            "description": "Title shown in the routing matrix and on each notification.",
            "example": "Sync failed"
          },
          "source": {
            "type": "string",
            "description": "The plugin that raises it; empty for a host type.",
            "example": "ntfy_relay"
          },
          "lowest_role": {
            "type": [
              "string",
              "null"
            ],
            "description": "The lowest role a patron type's offers may be open to: `member`,\n`administrator` or `owner`. `null` for an operational type, which\ngoes to channels and is not offered.",
            "example": "member"
          }
        }
      },
      "description": "Host types first, then plugin types by id."
    },
    "notifiers": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One notifier instance.",
        "required": [
          "plugin_instance_id",
          "plugin_key",
          "name",
          "channel",
          "personal",
          "address_fields",
          "account_mail",
          "delivery_reports"
        ],
        "properties": {
          "plugin_instance_id": {
            "type": "string",
            "description": "Plugin instance id.",
            "example": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
          },
          "plugin_key": {
            "type": "string",
            "description": "Canonical plugin key.",
            "example": "plugin:telegram"
          },
          "name": {
            "type": "string",
            "description": "Name shown in pickers.",
            "example": "Telegram"
          },
          "channel": {
            "type": "boolean",
            "description": "Whether administrators can make library channels on it.",
            "example": false
          },
          "personal": {
            "type": "boolean",
            "description": "Whether patrons can add their own address on it.",
            "example": true
          },
          "address_fields": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One field a patron fills in for a personal destination.",
              "required": [
                "key",
                "label",
                "required",
                "secret"
              ],
              "properties": {
                "key": {
                  "type": "string",
                  "description": "Key in the address document.",
                  "example": "chat_id"
                },
                "label": {
                  "type": "string",
                  "description": "Label shown on the form.",
                  "example": "Chat id"
                },
                "required": {
                  "type": "boolean",
                  "description": "Whether a destination must carry it.",
                  "example": true
                },
                "secret": {
                  "type": "boolean",
                  "description": "Whether the value is a secret: shown masked, never logged.",
                  "example": false
                }
              }
            },
            "description": "What a patron enters for a personal destination."
          },
          "account_mail": {
            "type": "boolean",
            "description": "Whether it can send account mail (invites, email verification and\npassword resets).",
            "example": false
          },
          "delivery_reports": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "What it reports about messages after its service took them:\n`delivered`, `delayed`, `bounced` and `complaint`. Empty for one that\nhears nothing back, whose log can only say `accepted`.",
            "example": [
              "delivered",
              "bounced"
            ]
          }
        }
      },
      "description": "Notifier instances installed on this server."
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/notifications/channels`

Lists the library's channels.

Access: the operator, an Owner or an Administrator.

**Access:** The operator, or a signed-in Owner or Administrator.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Responses

- `200` — The channels. Body: [`ChannelList`](schemas.md#channellist) (`application/json`)
  - `channels` *array of [`DestinationJson`](schemas.md#destinationjson)*, **required** — Oldest first.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/notifications/channels' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/notifications/channels' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/notifications/channels",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/notifications/channels", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/notifications/channels")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The channels.

```json
{
  "channels": [
    {
      "id": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d",
      "kind": "channel",
      "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b",
      "label": "Ops room",
      "failure_count": 0,
      "paused_at": "2026-11-21T10:00:00+00:00",
      "paused_reason": "unauthenticated: the webhook was deleted",
      "created_at": "2026-11-20T09:00:00+00:00"
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "The library's channels.",
  "required": [
    "channels"
  ],
  "properties": {
    "channels": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A destination as administrators and its owner see it. The address is\nnever returned: it may hold secrets.",
        "required": [
          "id",
          "kind",
          "plugin_instance_id",
          "label",
          "failure_count",
          "created_at"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "Destination id.",
            "example": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d"
          },
          "kind": {
            "type": "string",
            "description": "`channel` (the library's) or `personal` (a patron's).",
            "enum": [
              "channel",
              "personal"
            ]
          },
          "plugin_instance_id": {
            "type": "string",
            "description": "The notifier instance that carries it.",
            "example": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
          },
          "label": {
            "type": "string",
            "description": "Name shown in pickers.",
            "example": "Ops room"
          },
          "failure_count": {
            "type": "integer",
            "format": "int64",
            "description": "Deliveries in a row that ended `failed`, whether refused for good\nor out of attempts; a delivery, or resuming the destination, resets\nit to 0. It pauses at 5.",
            "example": 0
          },
          "paused_at": {
            "type": [
              "string",
              "null"
            ],
            "description": "When repeated failures paused it (RFC 3339); `null` while active.",
            "example": "2026-11-21T10:00:00+00:00"
          },
          "paused_reason": {
            "type": [
              "string",
              "null"
            ],
            "description": "Why it was paused.",
            "example": "unauthenticated: the webhook was deleted"
          },
          "created_at": {
            "type": "string",
            "description": "When it was made (RFC 3339).",
            "example": "2026-11-20T09:00:00+00:00"
          }
        }
      },
      "description": "Oldest first."
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/notifications/channels`

Makes a library channel on a notifier instance.

Access: the operator, an Owner or an Administrator.

**Access:** The operator, or a signed-in Owner or Administrator.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Request body

`application/json`: [`NewChannelBody`](schemas.md#newchannelbody)

- `plugin_instance_id` *string*, **required** — A notifier instance that sends to channels; its own settings say where (a webhook URL, a service key).
- `label` *string*, **required** — Name shown in the routing matrix, 1 to 128 bytes on one line.

### Responses

- `201` — The channel. Body: [`DestinationJson`](schemas.md#destinationjson) (`application/json`)
  - `id` *string*, **required** — Destination id.
  - `kind` *[`DestinationKind`](schemas.md#destinationkind)*, **required** — `channel` (the library's) or `personal` (a patron's).
  - `plugin_instance_id` *string*, **required** — The notifier instance that carries it.
  - `label` *string*, **required** — Name shown in pickers.
  - `failure_count` *integer (int64)*, **required** — Deliveries in a row that ended `failed`, whether refused for good or out of attempts; a delivery, or resuming the destination, resets it to 0. It pauses at 5.
  - `paused_at` *string or null* — When repeated failures paused it (RFC 3339); `null` while active.
  - `paused_reason` *string or null* — Why it was paused.
  - `created_at` *string*, **required** — When it was made (RFC 3339).
- `400` — A bad label, or an instance that is not a channel notifier. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `500` — The channel could not be written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/notifications/channels' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b", "label": "Ops room"}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/notifications/channels' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b", "label": "Ops room"}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/notifications/channels",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b", "label": "Ops room"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/notifications/channels", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b", "label": "Ops room"}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/notifications/channels")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b", "label": "Ops room"}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `201`: The channel.

```json
{
  "id": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d",
  "kind": "channel",
  "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b",
  "label": "Ops room",
  "failure_count": 0,
  "paused_at": "2026-11-21T10:00:00+00:00",
  "paused_reason": "unauthenticated: the webhook was deleted",
  "created_at": "2026-11-20T09:00:00+00:00"
}
```

Schema:

```json
{
  "type": "object",
  "description": "A destination as administrators and its owner see it. The address is\nnever returned: it may hold secrets.",
  "required": [
    "id",
    "kind",
    "plugin_instance_id",
    "label",
    "failure_count",
    "created_at"
  ],
  "properties": {
    "id": {
      "type": "string",
      "description": "Destination id.",
      "example": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d"
    },
    "kind": {
      "type": "string",
      "description": "`channel` (the library's) or `personal` (a patron's).",
      "enum": [
        "channel",
        "personal"
      ]
    },
    "plugin_instance_id": {
      "type": "string",
      "description": "The notifier instance that carries it.",
      "example": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
    },
    "label": {
      "type": "string",
      "description": "Name shown in pickers.",
      "example": "Ops room"
    },
    "failure_count": {
      "type": "integer",
      "format": "int64",
      "description": "Deliveries in a row that ended `failed`, whether refused for good\nor out of attempts; a delivery, or resuming the destination, resets\nit to 0. It pauses at 5.",
      "example": 0
    },
    "paused_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "When repeated failures paused it (RFC 3339); `null` while active.",
      "example": "2026-11-21T10:00:00+00:00"
    },
    "paused_reason": {
      "type": [
        "string",
        "null"
      ],
      "description": "Why it was paused.",
      "example": "unauthenticated: the webhook was deleted"
    },
    "created_at": {
      "type": "string",
      "description": "When it was made (RFC 3339).",
      "example": "2026-11-20T09:00:00+00:00"
    }
  }
}
```

Status `400`: A bad label, or an instance that is not a channel notifier. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "plugin instance 3f9c2b7e does not send to channels"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: missing field `plugin_instance_id` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `500`: The channel could not be written.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `DELETE /api/notifications/channels/{id}`

Deletes a channel with its routes and delivery-log rows.

Access: the operator, an Owner or an Administrator.

**Access:** The operator, or a signed-in Owner or Administrator.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Parameters

- `id` (path) *string*, **required** — Channel id.

### Responses

- `204` — The channel is gone. No body.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `404` — No such channel. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `500` — The channel could not be deleted. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/notifications/channels/<id>' \
    -X DELETE \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/notifications/channels/<id>' `
    -Method Delete `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.delete(
    "http://127.0.0.1:8787/api/notifications/channels/<id>",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/notifications/channels/<id>", {
  method: "DELETE",
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .delete("http://127.0.0.1:8787/api/notifications/channels/<id>")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `204`: The channel is gone. No body.

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `404`: No such channel.

```json
{
  "error": "channel 8a7b6c5d not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `500`: The channel could not be deleted.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `PATCH /api/notifications/channels/{id}`

Renames a channel.

Access: the operator, an Owner or an Administrator.

**Access:** The operator, or a signed-in Owner or Administrator.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Parameters

- `id` (path) *string*, **required** — Channel id.

### Request body

`application/json`: [`RenameBody`](schemas.md#renamebody)

- `label` *string*, **required** — The new name, 1 to 128 bytes on one line.

### Responses

- `200` — The channel. Body: [`DestinationJson`](schemas.md#destinationjson) (`application/json`)
  - `id` *string*, **required** — Destination id.
  - `kind` *[`DestinationKind`](schemas.md#destinationkind)*, **required** — `channel` (the library's) or `personal` (a patron's).
  - `plugin_instance_id` *string*, **required** — The notifier instance that carries it.
  - `label` *string*, **required** — Name shown in pickers.
  - `failure_count` *integer (int64)*, **required** — Deliveries in a row that ended `failed`, whether refused for good or out of attempts; a delivery, or resuming the destination, resets it to 0. It pauses at 5.
  - `paused_at` *string or null* — When repeated failures paused it (RFC 3339); `null` while active.
  - `paused_reason` *string or null* — Why it was paused.
  - `created_at` *string*, **required** — When it was made (RFC 3339).
- `400` — A bad label. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `404` — No such channel. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `500` — The channel could not be written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/notifications/channels/<id>' \
    -X PATCH \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{"label": "Ops room"}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/notifications/channels/<id>' `
    -Method Patch `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{"label": "Ops room"}'
```

```python
import requests

response = requests.patch(
    "http://127.0.0.1:8787/api/notifications/channels/<id>",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={"label": "Ops room"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/notifications/channels/<id>", {
  method: "PATCH",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({"label": "Ops room"}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .patch("http://127.0.0.1:8787/api/notifications/channels/<id>")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({"label": "Ops room"}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The channel.

```json
{
  "id": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d",
  "kind": "channel",
  "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b",
  "label": "Ops room",
  "failure_count": 0,
  "paused_at": "2026-11-21T10:00:00+00:00",
  "paused_reason": "unauthenticated: the webhook was deleted",
  "created_at": "2026-11-20T09:00:00+00:00"
}
```

Schema:

```json
{
  "type": "object",
  "description": "A destination as administrators and its owner see it. The address is\nnever returned: it may hold secrets.",
  "required": [
    "id",
    "kind",
    "plugin_instance_id",
    "label",
    "failure_count",
    "created_at"
  ],
  "properties": {
    "id": {
      "type": "string",
      "description": "Destination id.",
      "example": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d"
    },
    "kind": {
      "type": "string",
      "description": "`channel` (the library's) or `personal` (a patron's).",
      "enum": [
        "channel",
        "personal"
      ]
    },
    "plugin_instance_id": {
      "type": "string",
      "description": "The notifier instance that carries it.",
      "example": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
    },
    "label": {
      "type": "string",
      "description": "Name shown in pickers.",
      "example": "Ops room"
    },
    "failure_count": {
      "type": "integer",
      "format": "int64",
      "description": "Deliveries in a row that ended `failed`, whether refused for good\nor out of attempts; a delivery, or resuming the destination, resets\nit to 0. It pauses at 5.",
      "example": 0
    },
    "paused_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "When repeated failures paused it (RFC 3339); `null` while active.",
      "example": "2026-11-21T10:00:00+00:00"
    },
    "paused_reason": {
      "type": [
        "string",
        "null"
      ],
      "description": "Why it was paused.",
      "example": "unauthenticated: the webhook was deleted"
    },
    "created_at": {
      "type": "string",
      "description": "When it was made (RFC 3339).",
      "example": "2026-11-20T09:00:00+00:00"
    }
  }
}
```

Status `400`: A bad label. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "a destination label is one line of 1 to 128 bytes"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `404`: No such channel.

```json
{
  "error": "channel 8a7b6c5d not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: missing field `label` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `500`: The channel could not be written.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/notifications/channels/{id}/resume`

Resumes a channel repeated failures paused, and clears its failure
count.

Access: the operator, an Owner or an Administrator.

**Access:** The operator, or a signed-in Owner or Administrator.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Parameters

- `id` (path) *string*, **required** — Channel id.

### Responses

- `200` — The channel. Body: [`DestinationJson`](schemas.md#destinationjson) (`application/json`)
  - `id` *string*, **required** — Destination id.
  - `kind` *[`DestinationKind`](schemas.md#destinationkind)*, **required** — `channel` (the library's) or `personal` (a patron's).
  - `plugin_instance_id` *string*, **required** — The notifier instance that carries it.
  - `label` *string*, **required** — Name shown in pickers.
  - `failure_count` *integer (int64)*, **required** — Deliveries in a row that ended `failed`, whether refused for good or out of attempts; a delivery, or resuming the destination, resets it to 0. It pauses at 5.
  - `paused_at` *string or null* — When repeated failures paused it (RFC 3339); `null` while active.
  - `paused_reason` *string or null* — Why it was paused.
  - `created_at` *string*, **required** — When it was made (RFC 3339).
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `404` — No such channel. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `500` — The channel could not be written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/notifications/channels/<id>/resume' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/notifications/channels/<id>/resume' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/notifications/channels/<id>/resume",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/notifications/channels/<id>/resume", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/notifications/channels/<id>/resume")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The channel.

```json
{
  "id": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d",
  "kind": "channel",
  "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b",
  "label": "Ops room",
  "failure_count": 0,
  "paused_at": "2026-11-21T10:00:00+00:00",
  "paused_reason": "unauthenticated: the webhook was deleted",
  "created_at": "2026-11-20T09:00:00+00:00"
}
```

Schema:

```json
{
  "type": "object",
  "description": "A destination as administrators and its owner see it. The address is\nnever returned: it may hold secrets.",
  "required": [
    "id",
    "kind",
    "plugin_instance_id",
    "label",
    "failure_count",
    "created_at"
  ],
  "properties": {
    "id": {
      "type": "string",
      "description": "Destination id.",
      "example": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d"
    },
    "kind": {
      "type": "string",
      "description": "`channel` (the library's) or `personal` (a patron's).",
      "enum": [
        "channel",
        "personal"
      ]
    },
    "plugin_instance_id": {
      "type": "string",
      "description": "The notifier instance that carries it.",
      "example": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
    },
    "label": {
      "type": "string",
      "description": "Name shown in pickers.",
      "example": "Ops room"
    },
    "failure_count": {
      "type": "integer",
      "format": "int64",
      "description": "Deliveries in a row that ended `failed`, whether refused for good\nor out of attempts; a delivery, or resuming the destination, resets\nit to 0. It pauses at 5.",
      "example": 0
    },
    "paused_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "When repeated failures paused it (RFC 3339); `null` while active.",
      "example": "2026-11-21T10:00:00+00:00"
    },
    "paused_reason": {
      "type": [
        "string",
        "null"
      ],
      "description": "Why it was paused.",
      "example": "unauthenticated: the webhook was deleted"
    },
    "created_at": {
      "type": "string",
      "description": "When it was made (RFC 3339).",
      "example": "2026-11-20T09:00:00+00:00"
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `404`: No such channel.

```json
{
  "error": "channel 8a7b6c5d not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `500`: The channel could not be written.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/notifications/channels/{id}/test`

Sends a test notification to one channel, whatever the routes say.

The send runs as a job; its outcome lands in the delivery log.

Access: the operator, an Owner or an Administrator.

**Access:** The operator, or a signed-in Owner or Administrator.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Parameters

- `id` (path) *string*, **required** — Channel id.

### Responses

- `202` — The test is accepted. Its send job is queued, or, when the queue is full or enqueueing fails, may be queued by a later sweep. Body: [`TestSent`](schemas.md#testsent) (`application/json`)
  - `notification_id` *string*, **required** — The stored test notification.
  - `delivery_id` *string*, **required** — Its delivery; follow it in the delivery log.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `404` — No such channel. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `409` — The channel is paused; resume it first. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `500` — The test could not be written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/notifications/channels/<id>/test' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/notifications/channels/<id>/test' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/notifications/channels/<id>/test",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/notifications/channels/<id>/test", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/notifications/channels/<id>/test")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `202`: The test is accepted. Its send job is queued, or, when the queue is full or enqueueing fails, may be queued by a later sweep.

```json
{
  "notification_id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
  "delivery_id": "9e8d7c6b-5a4f-4e3d-8c2b-1a0f9e8d7c6b"
}
```

Schema:

```json
{
  "type": "object",
  "description": "The answer to a test send.",
  "required": [
    "notification_id",
    "delivery_id"
  ],
  "properties": {
    "notification_id": {
      "type": "string",
      "description": "The stored test notification.",
      "example": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e"
    },
    "delivery_id": {
      "type": "string",
      "description": "Its delivery; follow it in the delivery log.",
      "example": "9e8d7c6b-5a4f-4e3d-8c2b-1a0f9e8d7c6b"
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `404`: No such channel.

```json
{
  "error": "channel 8a7b6c5d not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `409`: The channel is paused; resume it first.

```json
{
  "error": "the channel is paused; resume it before testing it"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `500`: The test could not be written.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/notifications/notifiers/{id}/deliverability`

Runs a notifier instance's deliverability check.

The notifier sends the host's test message the way real messages go
and asks the checker services the operator approved how it scores,
then merges their findings into advice. It can take up to two minutes;
sends on that notifier wait behind it.

Access: the operator, an Owner or an Administrator.

**Access:** The operator, or a signed-in Owner or Administrator.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Parameters

- `id` (path) *string*, **required** — Plugin instance id of the notifier.

### Responses

- `200` — The checks and the merged advice. Body: [`DeliverabilityReportJson`](schemas.md#deliverabilityreportjson) (`application/json`)
  - `checks` *array of [`DeliverabilityCheckJson`](schemas.md#deliverabilitycheckjson)*, **required** — One entry per checker.
  - `advice` *array of [`DeliverabilityAdviceJson`](schemas.md#deliverabilityadvicejson)*, **required** — What to do, most urgent first.
- `400` — The instance is not a notifier with a deliverability check, or its settings are incomplete. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `409` — The notifier is not running on this server. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `502` — The notifier could not be reached, did not answer in time, or its report was refused. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/notifications/notifiers/<id>/deliverability' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/notifications/notifiers/<id>/deliverability' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/notifications/notifiers/<id>/deliverability",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/notifications/notifiers/<id>/deliverability", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/notifications/notifiers/<id>/deliverability")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The checks and the merged advice.

```json
{
  "checks": [
    {
      "service": "Postmark spam check",
      "outcome": "passed",
      "summary": "SpamAssassin score 0.8; under 5 passes",
      "report_url": "https://www.mail-tester.com/example-1a2b3c"
    }
  ],
  "advice": [
    {
      "outcome": "passed",
      "title": "Publish a DMARC record",
      "detail": "Add a TXT record at _dmarc.example.com, for example v=DMARC1; p=none.",
      "sources": [
        "DNS records"
      ]
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "The answer to a deliverability check.",
  "required": [
    "checks",
    "advice"
  ],
  "properties": {
    "checks": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One checker's result.",
        "required": [
          "service",
          "outcome",
          "summary"
        ],
        "properties": {
          "service": {
            "type": "string",
            "description": "The checker.",
            "example": "Postmark spam check"
          },
          "outcome": {
            "type": "string",
            "description": "How it came out.",
            "enum": [
              "passed",
              "warning",
              "failed",
              "skipped"
            ]
          },
          "summary": {
            "type": "string",
            "description": "One line on the result.",
            "example": "SpamAssassin score 0.8; under 5 passes"
          },
          "report_url": {
            "type": [
              "string",
              "null"
            ],
            "description": "The checker's full report, an `https` link, when it has one.",
            "example": "https://www.mail-tester.com/example-1a2b3c"
          }
        }
      },
      "description": "One entry per checker."
    },
    "advice": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One thing to do, merged from every check.",
        "required": [
          "outcome",
          "title",
          "detail",
          "sources"
        ],
        "properties": {
          "outcome": {
            "type": "string",
            "description": "`failed` is a fix, `warning` an improvement, `passed` what is\nalready right.",
            "enum": [
              "passed",
              "warning",
              "failed",
              "skipped"
            ]
          },
          "title": {
            "type": "string",
            "description": "Short heading.",
            "example": "Publish a DMARC record"
          },
          "detail": {
            "type": "string",
            "description": "What to change and where.",
            "example": "Add a TXT record at _dmarc.example.com, for example v=DMARC1; p=none."
          },
          "sources": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "The checks that raised it.",
            "example": [
              "DNS records"
            ]
          }
        }
      },
      "description": "What to do, most urgent first."
    }
  }
}
```

Status `400`: The instance is not a notifier with a deliverability check, or its settings are incomplete.

```json
{
  "error": "the notifier refused the check: the server setting is not set"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `409`: The notifier is not running on this server.

```json
{
  "error": "the notifier is not running on this server"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `502`: The notifier could not be reached, did not answer in time, or its report was refused.

```json
{
  "error": "the notifier could not run the check"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/notifications/routes`

Lists every routing rule.

Access: the operator, an Owner or an Administrator.

**Access:** The operator, or a signed-in Owner or Administrator.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Responses

- `200` — The routes, by type. Body: [`RouteTable`](schemas.md#routetable) (`application/json`)
  - `routes` *map of string to array of [`RouteJson`](schemas.md#routejson)*, **required** — Type id to its routes.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/notifications/routes' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/notifications/routes' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/notifications/routes",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/notifications/routes", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/notifications/routes")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The routes, by type.

```json
{
  "routes": {
    "test": [
      {
        "destination_id": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d",
        "min_severity": "info"
      }
    ]
  }
}
```

Schema:

```json
{
  "type": "object",
  "description": "Every routing rule, by type.",
  "required": [
    "routes"
  ],
  "properties": {
    "routes": {
      "type": "object",
      "description": "Type id to its routes.",
      "additionalProperties": {
        "type": "array",
        "items": {
          "type": "object",
          "description": "One route: a channel, or the built-in \"In app\" target, and the least\nseverity it takes.",
          "required": [
            "destination_id",
            "min_severity"
          ],
          "properties": {
            "destination_id": {
              "type": "string",
              "description": "The channel's id, or `in-app` for the built-in target that puts the\nnotification in every active Owner's and Administrator's inbox\n(the bell in the web app, and browser or desktop notifications where\nthey turned them on). `in-app` runs no plugin and is listed first.",
              "example": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d"
            },
            "min_severity": {
              "type": "string",
              "description": "`info`, `warning` or `critical`: notifications less urgent than\nthis skip the channel.",
              "example": "warning"
            }
          },
          "additionalProperties": false
        }
      },
      "propertyNames": {
        "type": "string"
      },
      "example": {
        "test": [
          {
            "destination_id": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d",
            "min_severity": "info"
          }
        ]
      }
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `PUT /api/notifications/routes/{type}`

Replaces the routes of one operational type.

Access: the operator, an Owner or an Administrator.

**Access:** The operator, or a signed-in Owner or Administrator.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Parameters

- `type` (path) *string*, **required** — Notification type id.

### Request body

`application/json`: [`RoutesBody`](schemas.md#routesbody)

- `routes` *array of [`RouteJson`](schemas.md#routejson)*, **required** — The type's routes, replacing the old ones; at most 32. Empty sends the type nowhere. At most 32 items.

### Responses

- `204` — The routes are replaced. No body.
- `400` — An unknown or patron type (either may still be cleared with no routes, to remove rules left from before the type changed), a bad severity, a personal destination, a repeat, or more than 32. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `404` — A destination does not exist. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `500` — The routes could not be written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/notifications/routes/<type>' \
    -X PUT \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{"routes": [{"destination_id": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d", "min_severity": "warning"}]}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/notifications/routes/<type>' `
    -Method Put `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{"routes": [{"destination_id": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d", "min_severity": "warning"}]}'
```

```python
import requests

response = requests.put(
    "http://127.0.0.1:8787/api/notifications/routes/<type>",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={"routes": [{"destination_id": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d", "min_severity": "warning"}]},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/notifications/routes/<type>", {
  method: "PUT",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({"routes": [{"destination_id": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d", "min_severity": "warning"}]}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .put("http://127.0.0.1:8787/api/notifications/routes/<type>")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({"routes": [{"destination_id": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d", "min_severity": "warning"}]}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `204`: The routes are replaced. No body.

Status `400`: An unknown or patron type (either may still be cleared with no routes, to remove rules left from before the type changed), a bad severity, a personal destination, a repeat, or more than 32. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "destination 8a7b6c5d is routed twice"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `404`: A destination does not exist.

```json
{
  "error": "notification destination 8a7b6c5d not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: missing field `routes` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `500`: The routes could not be written.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/notifications/offers`

Lists which notifiers patrons may pick for each patron type.

Access: the operator, an Owner or an Administrator.

**Access:** The operator, or a signed-in Owner or Administrator.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Responses

- `200` — The offers, by type. Body: [`OfferTable`](schemas.md#offertable) (`application/json`)
  - `offers` *map of string to array of [`OfferJson`](schemas.md#offerjson)*, **required** — Type id to its offers.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/notifications/offers' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/notifications/offers' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/notifications/offers",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/notifications/offers", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/notifications/offers")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The offers, by type.

```json
{
  "offers": {
    "discover:new_book": [
      {
        "default_on": true,
        "min_role": "member",
        "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
      }
    ]
  }
}
```

Schema:

```json
{
  "type": "object",
  "description": "Every patron offer, by type.",
  "required": [
    "offers"
  ],
  "properties": {
    "offers": {
      "type": "object",
      "description": "Type id to its offers.",
      "additionalProperties": {
        "type": "array",
        "items": {
          "type": "object",
          "description": "One notifier offered to patrons for a type.",
          "required": [
            "plugin_instance_id",
            "default_on"
          ],
          "properties": {
            "plugin_instance_id": {
              "type": "string",
              "description": "A notifier instance that sends to personal destinations.",
              "example": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
            },
            "default_on": {
              "type": "boolean",
              "description": "Whether a patron who chose nothing gets the type there.",
              "example": true
            },
            "min_role": {
              "type": [
                "string",
                "null"
              ],
              "description": "The lowest role it is open to: `member` (everyone), `administrator`\n(Administrators and Owners) or `owner`. Left out of a request, it is\nthe lowest the type allows: `administrator` for `staff_alerts`, else\n`member`. Always present in an answer.",
              "example": "member"
            }
          },
          "additionalProperties": false
        }
      },
      "propertyNames": {
        "type": "string"
      },
      "example": {
        "discover:new_book": [
          {
            "default_on": true,
            "min_role": "member",
            "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
          }
        ]
      }
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `PUT /api/notifications/offers/{type}`

Replaces which notifiers patrons may pick for one patron type.

Access: the operator, an Owner or an Administrator.

**Access:** The operator, or a signed-in Owner or Administrator.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Parameters

- `type` (path) *string*, **required** — Notification type id.

### Request body

`application/json`: [`OffersBody`](schemas.md#offersbody)

- `offers` *array of [`OfferJson`](schemas.md#offerjson)*, **required** — The type's offers, replacing the old ones; at most 32. Empty keeps the type in patrons' inboxes only. At most 32 items.

### Responses

- `204` — The offers are replaced. No body.
- `400` — An unknown or operational type (either may still be cleared with no offers, to remove offers left from before the type changed), an instance that is not a personal notifier, a repeat, more than 32, or a role that is unknown or below the lowest the type allows. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `500` — The offers could not be written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/notifications/offers/<type>' \
    -X PUT \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{"offers": [{"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b", "default_on": true}]}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/notifications/offers/<type>' `
    -Method Put `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{"offers": [{"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b", "default_on": true}]}'
```

```python
import requests

response = requests.put(
    "http://127.0.0.1:8787/api/notifications/offers/<type>",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={"offers": [{"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b", "default_on": True}]},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/notifications/offers/<type>", {
  method: "PUT",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({"offers": [{"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b", "default_on": true}]}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .put("http://127.0.0.1:8787/api/notifications/offers/<type>")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({"offers": [{"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b", "default_on": true}]}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `204`: The offers are replaced. No body.

Status `400`: An unknown or operational type (either may still be cleared with no offers, to remove offers left from before the type changed), an instance that is not a personal notifier, a repeat, more than 32, or a role that is unknown or below the lowest the type allows. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "plugin instance 3f9c2b7e does not send to patrons"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: missing field `offers` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `500`: The offers could not be written.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/notifications/deliveries`

Pages the delivery log, newest first.

Access: the operator, an Owner or an Administrator.

**Access:** The operator, or a signed-in Owner or Administrator.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Parameters

- `destination_id` (query) *string* — Only this destination's deliveries.
- `plugin_instance_id` (query) *string* — Only what this notifier instance sends.
- `kind` (query) *[`DestinationKind`](schemas.md#destinationkind)* — Only deliveries to library channels (`channel`), or only those to patrons' own addresses (`personal`). Any other value is refused with a plain-text 400.
- `cursor` (query) *string* — `next_cursor` of the previous page.
- `limit` (query) *integer (int64)* — Page size (default 50): a whole number, where 0 is read as 1 and anything from 201 up to 18446744073709551615 as 200; a negative or non-numeric value, or one past 18446744073709551615, is refused with a plain-text 400. A page may hold fewer rows than asked when the library's database returns fewer per read.

### Responses

- `200` — One page of deliveries. Body: [`DeliveryPage`](schemas.md#deliverypage) (`application/json`)
  - `deliveries` *array of [`DeliveryJson`](schemas.md#deliveryjson)*, **required** — Newest first.
  - `next_cursor` *string or null* — Pass as `cursor` for the next page; `null` on the last page, where paging stops.
- `400` — The cursor is not a valid cursor; pass back this route's own `next_cursor` (JSON). Or `kind` is not a known kind, or `limit` is not a whole number that fits in 64 bits (plain text, from the query parser). Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/notifications/deliveries' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/notifications/deliveries' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/notifications/deliveries",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/notifications/deliveries", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/notifications/deliveries")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: One page of deliveries.

```json
{
  "deliveries": [
    {
      "id": "9e8d7c6b-5a4f-4e3d-8c2b-1a0f9e8d7c6b",
      "notification_id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
      "notification_type": "test",
      "title": "Test notification",
      "destination_id": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d",
      "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b",
      "state": "accepted",
      "attempts": 1,
      "provider_id": "1700000000.000200",
      "place": "discord:channel:112233445566778899",
      "message_id": "1b2c3d4e.8a7b6c5d@example.com",
      "report": {
        "kind": "bounced",
        "code": "5.1.1",
        "at": "2026-11-21T10:05:00+00:00"
      },
      "recipients": [
        {
          "label": "o***@example.com",
          "state": "rejected"
        }
      ],
      "reason": "rate_limited: slow down",
      "created_at": "2026-11-21T10:00:00+00:00",
      "updated_at": "2026-11-21T10:00:02+00:00"
    }
  ],
  "next_cursor": "eyJjcmVhdGVkX2F0IjoiMjAyNi0xMS0yMVQxMDowMDowMCswMDowMCIsImlkIjoiOWU4ZCJ9"
}
```

Schema:

```json
{
  "type": "object",
  "description": "One page of the delivery log.",
  "required": [
    "deliveries"
  ],
  "properties": {
    "deliveries": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One delivery-log row.",
        "required": [
          "id",
          "notification_id",
          "notification_type",
          "title",
          "destination_id",
          "plugin_instance_id",
          "state",
          "attempts",
          "recipients",
          "created_at",
          "updated_at"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "Delivery id.",
            "example": "9e8d7c6b-5a4f-4e3d-8c2b-1a0f9e8d7c6b"
          },
          "notification_id": {
            "type": "string",
            "description": "The notification.",
            "example": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e"
          },
          "notification_type": {
            "type": "string",
            "description": "Its type.",
            "example": "test"
          },
          "title": {
            "type": "string",
            "description": "Its title.",
            "example": "Test notification"
          },
          "destination_id": {
            "type": "string",
            "description": "The destination.",
            "example": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d"
          },
          "plugin_instance_id": {
            "type": "string",
            "description": "The notifier instance.",
            "example": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
          },
          "state": {
            "type": "string",
            "description": "What sending it came to: `pending`, `accepted` (the service took it;\nnot proof that it arrived), `delivered` (the recipient's own service\nhas it), `ambiguous` (no answer came, so it may or may not have been\nsent), `failed` or `dropped`.",
            "example": "accepted"
          },
          "attempts": {
            "type": "integer",
            "format": "int64",
            "description": "Send attempts made.",
            "example": 1
          },
          "provider_id": {
            "type": [
              "string",
              "null"
            ],
            "description": "The service's id for the message.",
            "example": "1700000000.000200"
          },
          "place": {
            "type": [
              "string",
              "null"
            ],
            "description": "Where the message landed in the service, when its notifier says.",
            "example": "discord:channel:112233445566778899"
          },
          "message_id": {
            "type": [
              "string",
              "null"
            ],
            "description": "The id the notifier gave the message, such as an email's\n`Message-ID`.",
            "example": "1b2c3d4e.8a7b6c5d@example.com"
          },
          "report": {
            "oneOf": [
              {
                "type": "object",
                "description": "What the service said later, for a notifier with `delivery_reports`.",
                "required": [
                  "kind",
                  "at"
                ],
                "properties": {
                  "kind": {
                    "type": "string",
                    "description": "`delivered` (the recipient's own service has it), `delayed`,\n`bounced` (returned for good) or `complaint` (reported as spam).",
                    "example": "bounced"
                  },
                  "code": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "The service's short machine code, when it gave one.",
                    "example": "5.1.1"
                  },
                  "at": {
                    "type": "string",
                    "description": "When it happened (RFC 3339).",
                    "example": "2026-11-21T10:05:00+00:00"
                  }
                }
              },
              {
                "type": "null"
              }
            ]
          },
          "recipients": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "What became of one recipient of a delivery to several.",
              "required": [
                "label",
                "state"
              ],
              "properties": {
                "label": {
                  "type": "string",
                  "description": "Masked name of the recipient.",
                  "example": "o***@example.com"
                },
                "state": {
                  "type": "string",
                  "description": "`accepted`, `delivered`, `ambiguous`, `deferred` or `rejected`.",
                  "example": "rejected"
                },
                "code": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The service's short machine code, when it gave one.",
                  "example": "550 5.1.1"
                },
                "report": {
                  "oneOf": [
                    {
                      "type": "object",
                      "description": "What the service said later.",
                      "required": [
                        "kind",
                        "at"
                      ],
                      "properties": {
                        "kind": {
                          "type": "string",
                          "description": "`delivered` (the recipient's own service has it), `delayed`,\n`bounced` (returned for good) or `complaint` (reported as spam).",
                          "example": "bounced"
                        },
                        "code": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "The service's short machine code, when it gave one.",
                          "example": "5.1.1"
                        },
                        "at": {
                          "type": "string",
                          "description": "When it happened (RFC 3339).",
                          "example": "2026-11-21T10:05:00+00:00"
                        }
                      }
                    },
                    {
                      "type": "null"
                    }
                  ]
                }
              }
            },
            "description": "Each recipient, for a destination that sends to several."
          },
          "reason": {
            "type": [
              "string",
              "null"
            ],
            "description": "The last failure or retry reason.",
            "example": "rate_limited: slow down"
          },
          "created_at": {
            "type": "string",
            "description": "When it was made (RFC 3339).",
            "example": "2026-11-21T10:00:00+00:00"
          },
          "updated_at": {
            "type": "string",
            "description": "When it last changed (RFC 3339).",
            "example": "2026-11-21T10:00:02+00:00"
          }
        }
      },
      "description": "Newest first."
    },
    "next_cursor": {
      "type": [
        "string",
        "null"
      ],
      "description": "Pass as `cursor` for the next page; `null` on the last page, where\npaging stops.",
      "example": "eyJjcmVhdGVkX2F0IjoiMjAyNi0xMS0yMVQxMDowMDowMCswMDowMCIsImlkIjoiOWU4ZCJ9"
    }
  }
}
```

Status `400`: The cursor is not a valid cursor; pass back this route's own `next_cursor` (JSON). Or `kind` is not a known kind, or `limit` is not a whole number that fits in 64 bits (plain text, from the query parser).

```json
{
  "error": "invalid page cursor"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/notifications/account-mail`

Reads account mail's settings and whether it can be sent.

Access: the operator, an Owner or an Administrator.

**Access:** The operator, or a signed-in Owner or Administrator.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Responses

- `200` — The settings and status. Body: [`AccountMailStatus`](schemas.md#accountmailstatus) (`application/json`)
  - `plugin_instance_id` *string or null* — The notifier instance that sends account mail; `null` when none is chosen.
  - `ready` *boolean*, **required** — Whether invites and verification messages are sent.
  - `not_ready` *[`NotReady`](schemas.md#notready) or null* — Why not, when not ready.
  - `tested_at` *string (date-time) or null* — When this instance's service last took a test message.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/notifications/account-mail' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/notifications/account-mail' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/notifications/account-mail",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/notifications/account-mail", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/notifications/account-mail")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The settings and status.

```json
{
  "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b",
  "ready": true,
  "not_ready": "not_configured",
  "tested_at": "2026-11-23T10:00:00Z"
}
```

Schema:

```json
{
  "type": "object",
  "description": "Account mail's settings and whether it can be sent.",
  "required": [
    "ready"
  ],
  "properties": {
    "plugin_instance_id": {
      "type": [
        "string",
        "null"
      ],
      "description": "The notifier instance that sends account mail; `null` when none is\nchosen.",
      "example": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
    },
    "ready": {
      "type": "boolean",
      "description": "Whether invites and verification messages are sent.",
      "example": true
    },
    "not_ready": {
      "oneOf": [
        {
          "type": "string",
          "description": "Why not, when not ready.",
          "enum": [
            "not_configured",
            "notifier_missing",
            "no_public_origin"
          ]
        },
        {
          "type": "null"
        }
      ]
    },
    "tested_at": {
      "type": [
        "string",
        "null"
      ],
      "format": "date-time",
      "description": "When this instance's service last took a test message.",
      "example": "2026-11-23T10:00:00Z"
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `PUT /api/notifications/account-mail`

Chooses the notifier instance that sends account mail, or turns it
off. Choosing another instance clears the last test.

Access: the operator, an Owner or an Administrator.

**Access:** The operator, or a signed-in Owner or Administrator.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Request body

`application/json`: [`AccountMailSettingsBody`](schemas.md#accountmailsettingsbody)

- `plugin_instance_id` *string or null*, **required** — A notifier instance whose plugin sends account mail, or `null` to turn account mail off. The key is required.

### Responses

- `200` — The settings and status after the change. Body: [`AccountMailStatus`](schemas.md#accountmailstatus) (`application/json`)
  - `plugin_instance_id` *string or null* — The notifier instance that sends account mail; `null` when none is chosen.
  - `ready` *boolean*, **required** — Whether invites and verification messages are sent.
  - `not_ready` *[`NotReady`](schemas.md#notready) or null* — Why not, when not ready.
  - `tested_at` *string (date-time) or null* — When this instance's service last took a test message.
- `400` — The body is malformed, or the instance does not send account mail. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The body is not sent as `application/json`. As `text/plain`, when the request did not declare a JSON body. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `500` — The library could not be changed. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/notifications/account-mail' \
    -X PUT \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/notifications/account-mail' `
    -Method Put `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"}'
```

```python
import requests

response = requests.put(
    "http://127.0.0.1:8787/api/notifications/account-mail",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/notifications/account-mail", {
  method: "PUT",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .put("http://127.0.0.1:8787/api/notifications/account-mail")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The settings and status after the change.

```json
{
  "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b",
  "ready": true,
  "not_ready": "not_configured",
  "tested_at": "2026-11-23T10:00:00Z"
}
```

Schema:

```json
{
  "type": "object",
  "description": "Account mail's settings and whether it can be sent.",
  "required": [
    "ready"
  ],
  "properties": {
    "plugin_instance_id": {
      "type": [
        "string",
        "null"
      ],
      "description": "The notifier instance that sends account mail; `null` when none is\nchosen.",
      "example": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
    },
    "ready": {
      "type": "boolean",
      "description": "Whether invites and verification messages are sent.",
      "example": true
    },
    "not_ready": {
      "oneOf": [
        {
          "type": "string",
          "description": "Why not, when not ready.",
          "enum": [
            "not_configured",
            "notifier_missing",
            "no_public_origin"
          ]
        },
        {
          "type": "null"
        }
      ]
    },
    "tested_at": {
      "type": [
        "string",
        "null"
      ],
      "format": "date-time",
      "description": "When this instance's service last took a test message.",
      "example": "2026-11-23T10:00:00Z"
    }
  }
}
```

Status `400`: The body is malformed, or the instance does not send account mail. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "that notifier does not send account mail"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The body is not sent as `application/json`. As `text/plain`, when the request did not declare a JSON body.

```json
{
  "error": "send the body with Content-Type: application/json"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: missing field `plugin_instance_id` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `500`: The library could not be changed.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/notifications/account-mail/messages`

Pages the account mail of the last 30 days, newest first: invites,
verification and reset links, and account notices, with what became of
each.

Access: the operator, an Owner or an Administrator.

**Access:** The operator, or a signed-in Owner or Administrator.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Parameters

- `cursor` (query) *string* — `next_cursor` of the previous page.
- `limit` (query) *integer (int64)* — Page size (default 50), read as the delivery log's `limit` is.

### Responses

- `200` — One page of messages. Body: [`AccountMailPage`](schemas.md#accountmailpage) (`application/json`)
  - `messages` *array of [`AccountMailJson`](schemas.md#accountmailjson)*, **required** — Newest first.
  - `next_cursor` *string or null* — Pass as `cursor` for the next page; `null` on the last page.
- `400` — The cursor is not a valid cursor; pass back this route's own `next_cursor` (JSON). Or `limit` is not a whole number that fits in 64 bits (plain text, from the query parser). Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/notifications/account-mail/messages' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/notifications/account-mail/messages' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/notifications/account-mail/messages",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/notifications/account-mail/messages", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/notifications/account-mail/messages")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: One page of messages.

```json
{
  "messages": [
    {
      "mail_id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
      "kind": "test",
      "user_id": 7,
      "user_name": "Sam Reader",
      "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b",
      "state": "accepted",
      "attempts": 1,
      "reason": "unavailable: the server could not be reached",
      "report": {
        "kind": "bounced",
        "code": "5.1.1",
        "at": "2026-11-21T10:05:00+00:00"
      },
      "created_at": "2026-11-23T10:00:00+00:00",
      "updated_at": "2026-11-23T10:00:02+00:00"
    }
  ],
  "next_cursor": "eyJjcmVhdGVkX2F0IjoiMjAyNi0xMS0yMVQxMDowMDowMCswMDowMCIsImlkIjoiOWU4ZCJ9"
}
```

Schema:

```json
{
  "type": "object",
  "description": "One page of the account-mail log.",
  "required": [
    "messages"
  ],
  "properties": {
    "messages": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One message in the account-mail log. It never holds the link the\nmessage carried.",
        "required": [
          "mail_id",
          "kind",
          "user_id",
          "plugin_instance_id",
          "state",
          "attempts",
          "created_at",
          "updated_at"
        ],
        "properties": {
          "mail_id": {
            "type": "string",
            "description": "Message id.",
            "example": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e"
          },
          "kind": {
            "type": "string",
            "description": "What it says.",
            "enum": [
              "test",
              "invite",
              "verify_email",
              "password_reset",
              "password_changed",
              "recovery_started",
              "recovery_completed",
              "recovery_alert"
            ]
          },
          "user_id": {
            "type": "integer",
            "format": "int64",
            "description": "The user it is for.",
            "example": 7
          },
          "user_name": {
            "type": [
              "string",
              "null"
            ],
            "description": "The user's name, sign-in name or address, the first one set.",
            "example": "Sam Reader"
          },
          "plugin_instance_id": {
            "type": "string",
            "description": "The notifier instance that sends it.",
            "example": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
          },
          "state": {
            "type": "string",
            "description": "What sending it came to, as in the delivery log: `pending`,\n`accepted`, `delivered`, `ambiguous`, `failed` or `dropped`.",
            "example": "accepted"
          },
          "attempts": {
            "type": "integer",
            "format": "int64",
            "description": "Send attempts made.",
            "example": 1
          },
          "reason": {
            "type": [
              "string",
              "null"
            ],
            "description": "Why the last attempt failed, or why it was dropped.",
            "example": "unavailable: the server could not be reached"
          },
          "report": {
            "oneOf": [
              {
                "type": "object",
                "description": "What the service said later, for a notifier with `delivery_reports`.",
                "required": [
                  "kind",
                  "at"
                ],
                "properties": {
                  "kind": {
                    "type": "string",
                    "description": "`delivered` (the recipient's own service has it), `delayed`,\n`bounced` (returned for good) or `complaint` (reported as spam).",
                    "example": "bounced"
                  },
                  "code": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "The service's short machine code, when it gave one.",
                    "example": "5.1.1"
                  },
                  "at": {
                    "type": "string",
                    "description": "When it happened (RFC 3339).",
                    "example": "2026-11-21T10:05:00+00:00"
                  }
                }
              },
              {
                "type": "null"
              }
            ]
          },
          "created_at": {
            "type": "string",
            "description": "When it was queued (RFC 3339).",
            "example": "2026-11-23T10:00:00+00:00"
          },
          "updated_at": {
            "type": "string",
            "description": "When it last changed (RFC 3339).",
            "example": "2026-11-23T10:00:02+00:00"
          }
        }
      },
      "description": "Newest first."
    },
    "next_cursor": {
      "type": [
        "string",
        "null"
      ],
      "description": "Pass as `cursor` for the next page; `null` on the last page.",
      "example": "eyJjcmVhdGVkX2F0IjoiMjAyNi0xMS0yMVQxMDowMDowMCswMDowMCIsImlkIjoiOWU4ZCJ9"
    }
  }
}
```

Status `400`: The cursor is not a valid cursor; pass back this route's own `next_cursor` (JSON). Or `limit` is not a whole number that fits in 64 bits (plain text, from the query parser).

```json
{
  "error": "invalid page cursor"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/notifications/account-mail/test`

Sends a test message to the caller's own email address through the
account-mail notifier. Its service taking the message marks the notifier
tested, which self-service password reset requires.

Access: an Owner or an Administrator with an email address.

**Access:** The operator, or a signed-in Owner or Administrator.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Responses

- `202` — The test is queued. Body: [`AccountMailQueued`](schemas.md#accountmailqueued) (`application/json`)
  - `mail_id` *string*, **required** — The message's id. The send runs as a job; its outcome is kept for 30 days.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator, or is the operator, who has no address. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `409` — The caller has no email address, or account mail is not set up. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `500` — The test could not be written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/notifications/account-mail/test' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/notifications/account-mail/test' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/notifications/account-mail/test",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/notifications/account-mail/test", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/notifications/account-mail/test")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `202`: The test is queued.

```json
{
  "mail_id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e"
}
```

Schema:

```json
{
  "type": "object",
  "description": "The answer to a queued account mail.",
  "required": [
    "mail_id"
  ],
  "properties": {
    "mail_id": {
      "type": "string",
      "description": "The message's id. The send runs as a job; its outcome is kept for\n30 days.",
      "example": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e"
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator, or is the operator, who has no address. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `409`: The caller has no email address, or account mail is not set up.

```json
{
  "error": "account mail is not set up; choose a notifier first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `500`: The test could not be written.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/me/notifications`

Reads the caller's notification settings: the types they can receive
beyond the inbox, what they chose, and their destinations.

Access: any signed-in library user, for their own settings, or an
operator session acting as a library user; a plain operator session or
the operator token has none.

**Access:** The operator, or any signed-in user.

**Credentials:** `portalSession` or `operatorSession`

### Responses

- `200` — The settings. Body: [`PatronSettings`](schemas.md#patronsettings) (`application/json`)
  - `types` *array of [`PatronTypeJson`](schemas.md#patrontypejson)*, **required** — Patron types administrators offer a notifier for.
  - `destinations` *array of [`DestinationJson`](schemas.md#destinationjson)*, **required** — The patron's own destinations.
  - `notifiers` *array of [`NotifierJson`](schemas.md#notifierjson)*, **required** — Notifiers the patron can add a destination on.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/me/notifications' \
    -b 'bookclerk_portal_session=<portalSession>'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/me/notifications' `
    -WebSession $session
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/me/notifications",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/me/notifications", {
  headers: { Cookie: "bookclerk_portal_session=<portalSession>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/me/notifications")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The settings.

```json
{
  "types": [
    {
      "id": "discover:new_book",
      "title": "A new book you might like",
      "offers": [
        {
          "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b",
          "name": "Telegram",
          "default_on": true
        }
      ],
      "chosen": false,
      "enabled": true,
      "destination_ids": []
    }
  ],
  "destinations": [
    {
      "id": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d",
      "kind": "channel",
      "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b",
      "label": "Ops room",
      "failure_count": 0,
      "paused_at": "2026-11-21T10:00:00+00:00",
      "paused_reason": "unauthenticated: the webhook was deleted",
      "created_at": "2026-11-20T09:00:00+00:00"
    }
  ],
  "notifiers": [
    {
      "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b",
      "plugin_key": "plugin:telegram",
      "name": "Telegram",
      "channel": false,
      "personal": true,
      "address_fields": [
        {
          "key": "chat_id",
          "label": "Chat id",
          "required": true,
          "secret": false
        }
      ],
      "account_mail": false,
      "delivery_reports": [
        "delivered",
        "bounced"
      ]
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "A patron's notification settings.",
  "required": [
    "types",
    "destinations",
    "notifiers"
  ],
  "properties": {
    "types": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One patron type and what the patron chose for it.",
        "required": [
          "id",
          "title",
          "offers",
          "chosen",
          "enabled",
          "destination_ids"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "Type id.",
            "example": "discover:new_book"
          },
          "title": {
            "type": "string",
            "description": "Title.",
            "example": "A new book you might like"
          },
          "offers": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One notifier a patron may pick for a type.",
              "required": [
                "plugin_instance_id",
                "name",
                "default_on"
              ],
              "properties": {
                "plugin_instance_id": {
                  "type": "string",
                  "description": "The notifier instance.",
                  "example": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
                },
                "name": {
                  "type": "string",
                  "description": "Its name.",
                  "example": "Telegram"
                },
                "default_on": {
                  "type": "boolean",
                  "description": "Whether the type goes there when the patron chose nothing.",
                  "example": true
                }
              }
            },
            "description": "Notifiers offered for it."
          },
          "chosen": {
            "type": "boolean",
            "description": "Whether the patron made a choice; without one the defaults apply.",
            "example": false
          },
          "enabled": {
            "type": "boolean",
            "description": "The patron's preference, not a delivery result: `false` keeps the\ntype in the inbox only. `true` when nothing is chosen, in which case\nthe offers' defaults pick where it goes.",
            "example": true
          },
          "destination_ids": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "The destinations the patron saved for it, when chosen. These are\nsaved choices, not live targets: routing skips one whose notifier is\nno longer offered for the type, so check `offers` before showing one\nas eligible or sending the list back.",
            "example": []
          }
        }
      },
      "description": "Patron types administrators offer a notifier for."
    },
    "destinations": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A destination as administrators and its owner see it. The address is\nnever returned: it may hold secrets.",
        "required": [
          "id",
          "kind",
          "plugin_instance_id",
          "label",
          "failure_count",
          "created_at"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "Destination id.",
            "example": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d"
          },
          "kind": {
            "type": "string",
            "description": "`channel` (the library's) or `personal` (a patron's).",
            "enum": [
              "channel",
              "personal"
            ]
          },
          "plugin_instance_id": {
            "type": "string",
            "description": "The notifier instance that carries it.",
            "example": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
          },
          "label": {
            "type": "string",
            "description": "Name shown in pickers.",
            "example": "Ops room"
          },
          "failure_count": {
            "type": "integer",
            "format": "int64",
            "description": "Deliveries in a row that ended `failed`, whether refused for good\nor out of attempts; a delivery, or resuming the destination, resets\nit to 0. It pauses at 5.",
            "example": 0
          },
          "paused_at": {
            "type": [
              "string",
              "null"
            ],
            "description": "When repeated failures paused it (RFC 3339); `null` while active.",
            "example": "2026-11-21T10:00:00+00:00"
          },
          "paused_reason": {
            "type": [
              "string",
              "null"
            ],
            "description": "Why it was paused.",
            "example": "unauthenticated: the webhook was deleted"
          },
          "created_at": {
            "type": "string",
            "description": "When it was made (RFC 3339).",
            "example": "2026-11-20T09:00:00+00:00"
          }
        }
      },
      "description": "The patron's own destinations."
    },
    "notifiers": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One notifier instance.",
        "required": [
          "plugin_instance_id",
          "plugin_key",
          "name",
          "channel",
          "personal",
          "address_fields",
          "account_mail",
          "delivery_reports"
        ],
        "properties": {
          "plugin_instance_id": {
            "type": "string",
            "description": "Plugin instance id.",
            "example": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
          },
          "plugin_key": {
            "type": "string",
            "description": "Canonical plugin key.",
            "example": "plugin:telegram"
          },
          "name": {
            "type": "string",
            "description": "Name shown in pickers.",
            "example": "Telegram"
          },
          "channel": {
            "type": "boolean",
            "description": "Whether administrators can make library channels on it.",
            "example": false
          },
          "personal": {
            "type": "boolean",
            "description": "Whether patrons can add their own address on it.",
            "example": true
          },
          "address_fields": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One field a patron fills in for a personal destination.",
              "required": [
                "key",
                "label",
                "required",
                "secret"
              ],
              "properties": {
                "key": {
                  "type": "string",
                  "description": "Key in the address document.",
                  "example": "chat_id"
                },
                "label": {
                  "type": "string",
                  "description": "Label shown on the form.",
                  "example": "Chat id"
                },
                "required": {
                  "type": "boolean",
                  "description": "Whether a destination must carry it.",
                  "example": true
                },
                "secret": {
                  "type": "boolean",
                  "description": "Whether the value is a secret: shown masked, never logged.",
                  "example": false
                }
              }
            },
            "description": "What a patron enters for a personal destination."
          },
          "account_mail": {
            "type": "boolean",
            "description": "Whether it can send account mail (invites, email verification and\npassword resets).",
            "example": false
          },
          "delivery_reports": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "What it reports about messages after its service took them:\n`delivered`, `delayed`, `bounced` and `complaint`. Empty for one that\nhears nothing back, whose log can only say `accepted`.",
            "example": [
              "delivered",
              "bounced"
            ]
          }
        }
      },
      "description": "Notifiers the patron can add a destination on."
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `PUT /api/me/notifications/choices/{type}`

Sets what the caller gets for one patron type, replacing the defaults.

Access: any signed-in library user, for their own settings, or an
operator session acting as a library user; a plain operator session or
the operator token has none.

**Access:** The operator, or any signed-in user.

**Credentials:** `portalSession` or `operatorSession`

### Parameters

- `type` (path) *string*, **required** — Notification type id.

### Request body

`application/json`: [`ChoiceBody`](schemas.md#choicebody)

- `enabled` *boolean*, **required** — `false` keeps the type in the inbox only.
- `destination_ids` *array of string* — The caller's own destinations it goes to; at most 32. Left out or empty, the type goes to no destination outside the inbox, even with `enabled: true`; delete the choice to return to the defaults. At most 32 items.

### Responses

- `204` — The choice is saved. No body.
- `400` — A bad type id, a repeat, more than 32 destinations, or (when enabled) a destination on a notifier not offered for the type. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `404` — A destination is not one of the caller's. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `500` — The choice could not be written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/me/notifications/choices/<type>' \
    -X PUT \
    -b 'bookclerk_portal_session=<portalSession>' \
    -H 'Origin: http://127.0.0.1:8787' \
    -H 'Content-Type: application/json' \
    -d '{"enabled": true}'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/me/notifications/choices/<type>' `
    -Method Put `
    -WebSession $session `
    -Headers @{ Origin = 'http://127.0.0.1:8787' } `
    -ContentType 'application/json' `
    -Body '{"enabled": true}'
```

```python
import requests

response = requests.put(
    "http://127.0.0.1:8787/api/me/notifications/choices/<type>",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>", "Origin": "http://127.0.0.1:8787"},
    json={"enabled": True},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/me/notifications/choices/<type>", {
  method: "PUT",
  headers: { Cookie: "bookclerk_portal_session=<portalSession>", Origin: "http://127.0.0.1:8787", "Content-Type": "application/json" },
  body: JSON.stringify({"enabled": true}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .put("http://127.0.0.1:8787/api/me/notifications/choices/<type>")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .header("Origin", "http://127.0.0.1:8787")
    .json(&serde_json::json!({"enabled": true}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `204`: The choice is saved. No body.

Status `400`: A bad type id, a repeat, more than 32 destinations, or (when enabled) a destination on a notifier not offered for the type. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "destination 8a7b6c5d is chosen twice"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `404`: A destination is not one of the caller's.

```json
{
  "error": "notification destination 8a7b6c5d not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: missing field `enabled` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `500`: The choice could not be written.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `DELETE /api/me/notifications/choices/{type}`

Drops the caller's choice for one type, so the defaults apply again.

Access: any signed-in library user, for their own settings, or an
operator session acting as a library user; a plain operator session or
the operator token has none.

**Access:** The operator, or any signed-in user.

**Credentials:** `portalSession` or `operatorSession`

### Parameters

- `type` (path) *string*, **required** — Notification type id.

### Responses

- `204` — The defaults apply again. No body.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `500` — The choice could not be removed. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/me/notifications/choices/<type>' \
    -X DELETE \
    -b 'bookclerk_portal_session=<portalSession>' \
    -H 'Origin: http://127.0.0.1:8787'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/me/notifications/choices/<type>' `
    -Method Delete `
    -WebSession $session `
    -Headers @{ Origin = 'http://127.0.0.1:8787' }
```

```python
import requests

response = requests.delete(
    "http://127.0.0.1:8787/api/me/notifications/choices/<type>",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>", "Origin": "http://127.0.0.1:8787"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/me/notifications/choices/<type>", {
  method: "DELETE",
  headers: { Cookie: "bookclerk_portal_session=<portalSession>", Origin: "http://127.0.0.1:8787" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .delete("http://127.0.0.1:8787/api/me/notifications/choices/<type>")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .header("Origin", "http://127.0.0.1:8787")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `204`: The defaults apply again. No body.

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `500`: The choice could not be removed.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/me/notifications/destinations`

Adds a personal destination for the caller.

The notifier normalises and checks the address first
(`Notifier.validateDestination`); the host checks its answer again
against the declared fields before saving it.

Access: any signed-in library user, for their own settings, or an
operator session acting as a library user; a plain operator session or
the operator token has none.

**Access:** The operator, or any signed-in user.

**Credentials:** `portalSession` or `operatorSession`

### Request body

`application/json`: [`NewPersonalBody`](schemas.md#newpersonalbody)

- `plugin_instance_id` *string*, **required** — A notifier instance that sends to patrons.
- `address` *map of string to string*, **required** — The address, as the notifier's `address_fields` describe it: a flat object of strings. A key written twice is refused (`422`) rather than one value kept.
- `label` *string or null* — Name shown in pickers; the notifier's own label for the address, or the notifier's name, when absent.

### Responses

- `201` — The destination. Body: [`DestinationJson`](schemas.md#destinationjson) (`application/json`)
  - `id` *string*, **required** — Destination id.
  - `kind` *[`DestinationKind`](schemas.md#destinationkind)*, **required** — `channel` (the library's) or `personal` (a patron's).
  - `plugin_instance_id` *string*, **required** — The notifier instance that carries it.
  - `label` *string*, **required** — Name shown in pickers.
  - `failure_count` *integer (int64)*, **required** — Deliveries in a row that ended `failed`, whether refused for good or out of attempts; a delivery, or resuming the destination, resets it to 0. It pauses at 5.
  - `paused_at` *string or null* — When repeated failures paused it (RFC 3339); `null` while active.
  - `paused_reason` *string or null* — Why it was paused.
  - `created_at` *string*, **required** — When it was made (RFC 3339).
- `400` — A bad address or label, an instance that does not send to patrons or is not offered for any type, or a patron who already keeps 32 addresses. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `409` — The notifier is not running on this server. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `500` — The destination could not be written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `502` — The notifier could not be reached, or the host could not use its reply (for example a normalised address missing a required field). Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/me/notifications/destinations' \
    -X POST \
    -b 'bookclerk_portal_session=<portalSession>' \
    -H 'Origin: http://127.0.0.1:8787' \
    -H 'Content-Type: application/json' \
    -d '{"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b", "address": {"chat_id": "123456789"}}'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/me/notifications/destinations' `
    -Method Post `
    -WebSession $session `
    -Headers @{ Origin = 'http://127.0.0.1:8787' } `
    -ContentType 'application/json' `
    -Body '{"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b", "address": {"chat_id": "123456789"}}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/me/notifications/destinations",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>", "Origin": "http://127.0.0.1:8787"},
    json={"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b", "address": {"chat_id": "123456789"}},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/me/notifications/destinations", {
  method: "POST",
  headers: { Cookie: "bookclerk_portal_session=<portalSession>", Origin: "http://127.0.0.1:8787", "Content-Type": "application/json" },
  body: JSON.stringify({"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b", "address": {"chat_id": "123456789"}}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/me/notifications/destinations")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .header("Origin", "http://127.0.0.1:8787")
    .json(&serde_json::json!({"plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b", "address": {"chat_id": "123456789"}}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `201`: The destination.

```json
{
  "id": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d",
  "kind": "channel",
  "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b",
  "label": "Ops room",
  "failure_count": 0,
  "paused_at": "2026-11-21T10:00:00+00:00",
  "paused_reason": "unauthenticated: the webhook was deleted",
  "created_at": "2026-11-20T09:00:00+00:00"
}
```

Schema:

```json
{
  "type": "object",
  "description": "A destination as administrators and its owner see it. The address is\nnever returned: it may hold secrets.",
  "required": [
    "id",
    "kind",
    "plugin_instance_id",
    "label",
    "failure_count",
    "created_at"
  ],
  "properties": {
    "id": {
      "type": "string",
      "description": "Destination id.",
      "example": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d"
    },
    "kind": {
      "type": "string",
      "description": "`channel` (the library's) or `personal` (a patron's).",
      "enum": [
        "channel",
        "personal"
      ]
    },
    "plugin_instance_id": {
      "type": "string",
      "description": "The notifier instance that carries it.",
      "example": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
    },
    "label": {
      "type": "string",
      "description": "Name shown in pickers.",
      "example": "Ops room"
    },
    "failure_count": {
      "type": "integer",
      "format": "int64",
      "description": "Deliveries in a row that ended `failed`, whether refused for good\nor out of attempts; a delivery, or resuming the destination, resets\nit to 0. It pauses at 5.",
      "example": 0
    },
    "paused_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "When repeated failures paused it (RFC 3339); `null` while active.",
      "example": "2026-11-21T10:00:00+00:00"
    },
    "paused_reason": {
      "type": [
        "string",
        "null"
      ],
      "description": "Why it was paused.",
      "example": "unauthenticated: the webhook was deleted"
    },
    "created_at": {
      "type": "string",
      "description": "When it was made (RFC 3339).",
      "example": "2026-11-20T09:00:00+00:00"
    }
  }
}
```

Status `400`: A bad address or label, an instance that does not send to patrons or is not offered for any type, or a patron who already keeps 32 addresses. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "address field `chat_id` is required"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `409`: The notifier is not running on this server.

```json
{
  "error": "the notifier is not running on this server"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: missing field `plugin_instance_id` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `500`: The destination could not be written.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `502`: The notifier could not be reached, or the host could not use its reply (for example a normalised address missing a required field).

```json
{
  "error": "the notifier could not check the address"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `DELETE /api/me/notifications/destinations/{id}`

Deletes one of the caller's destinations.

Access: any signed-in library user, for their own settings, or an
operator session acting as a library user; a plain operator session or
the operator token has none.

**Access:** The operator, or any signed-in user.

**Credentials:** `portalSession` or `operatorSession`

### Parameters

- `id` (path) *string*, **required** — Destination id.

### Responses

- `204` — The destination is gone. No body.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `404` — Not one of the caller's destinations. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `500` — The destination could not be deleted. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/me/notifications/destinations/<id>' \
    -X DELETE \
    -b 'bookclerk_portal_session=<portalSession>' \
    -H 'Origin: http://127.0.0.1:8787'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/me/notifications/destinations/<id>' `
    -Method Delete `
    -WebSession $session `
    -Headers @{ Origin = 'http://127.0.0.1:8787' }
```

```python
import requests

response = requests.delete(
    "http://127.0.0.1:8787/api/me/notifications/destinations/<id>",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>", "Origin": "http://127.0.0.1:8787"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/me/notifications/destinations/<id>", {
  method: "DELETE",
  headers: { Cookie: "bookclerk_portal_session=<portalSession>", Origin: "http://127.0.0.1:8787" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .delete("http://127.0.0.1:8787/api/me/notifications/destinations/<id>")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .header("Origin", "http://127.0.0.1:8787")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `204`: The destination is gone. No body.

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `404`: Not one of the caller's destinations.

```json
{
  "error": "destination 8a7b6c5d not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `500`: The destination could not be deleted.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/me/notifications/destinations/{id}/resume`

Resumes one of the caller's destinations that repeated failures paused,
and clears its failure count.

Access: any signed-in library user, for their own settings, or an
operator session acting as a library user; a plain operator session or
the operator token has none.

**Access:** The operator, or any signed-in user.

**Credentials:** `portalSession` or `operatorSession`

### Parameters

- `id` (path) *string*, **required** — Destination id.

### Responses

- `200` — The destination. Body: [`DestinationJson`](schemas.md#destinationjson) (`application/json`)
  - `id` *string*, **required** — Destination id.
  - `kind` *[`DestinationKind`](schemas.md#destinationkind)*, **required** — `channel` (the library's) or `personal` (a patron's).
  - `plugin_instance_id` *string*, **required** — The notifier instance that carries it.
  - `label` *string*, **required** — Name shown in pickers.
  - `failure_count` *integer (int64)*, **required** — Deliveries in a row that ended `failed`, whether refused for good or out of attempts; a delivery, or resuming the destination, resets it to 0. It pauses at 5.
  - `paused_at` *string or null* — When repeated failures paused it (RFC 3339); `null` while active.
  - `paused_reason` *string or null* — Why it was paused.
  - `created_at` *string*, **required** — When it was made (RFC 3339).
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `404` — Not one of the caller's destinations. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `500` — The destination could not be written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/me/notifications/destinations/<id>/resume' \
    -X POST \
    -b 'bookclerk_portal_session=<portalSession>' \
    -H 'Origin: http://127.0.0.1:8787'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/me/notifications/destinations/<id>/resume' `
    -Method Post `
    -WebSession $session `
    -Headers @{ Origin = 'http://127.0.0.1:8787' }
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/me/notifications/destinations/<id>/resume",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>", "Origin": "http://127.0.0.1:8787"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/me/notifications/destinations/<id>/resume", {
  method: "POST",
  headers: { Cookie: "bookclerk_portal_session=<portalSession>", Origin: "http://127.0.0.1:8787" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/me/notifications/destinations/<id>/resume")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .header("Origin", "http://127.0.0.1:8787")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The destination.

```json
{
  "id": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d",
  "kind": "channel",
  "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b",
  "label": "Ops room",
  "failure_count": 0,
  "paused_at": "2026-11-21T10:00:00+00:00",
  "paused_reason": "unauthenticated: the webhook was deleted",
  "created_at": "2026-11-20T09:00:00+00:00"
}
```

Schema:

```json
{
  "type": "object",
  "description": "A destination as administrators and its owner see it. The address is\nnever returned: it may hold secrets.",
  "required": [
    "id",
    "kind",
    "plugin_instance_id",
    "label",
    "failure_count",
    "created_at"
  ],
  "properties": {
    "id": {
      "type": "string",
      "description": "Destination id.",
      "example": "8a7b6c5d-4e3f-4a2b-9c1d-0e9f8a7b6c5d"
    },
    "kind": {
      "type": "string",
      "description": "`channel` (the library's) or `personal` (a patron's).",
      "enum": [
        "channel",
        "personal"
      ]
    },
    "plugin_instance_id": {
      "type": "string",
      "description": "The notifier instance that carries it.",
      "example": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
    },
    "label": {
      "type": "string",
      "description": "Name shown in pickers.",
      "example": "Ops room"
    },
    "failure_count": {
      "type": "integer",
      "format": "int64",
      "description": "Deliveries in a row that ended `failed`, whether refused for good\nor out of attempts; a delivery, or resuming the destination, resets\nit to 0. It pauses at 5.",
      "example": 0
    },
    "paused_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "When repeated failures paused it (RFC 3339); `null` while active.",
      "example": "2026-11-21T10:00:00+00:00"
    },
    "paused_reason": {
      "type": [
        "string",
        "null"
      ],
      "description": "Why it was paused.",
      "example": "unauthenticated: the webhook was deleted"
    },
    "created_at": {
      "type": "string",
      "description": "When it was made (RFC 3339).",
      "example": "2026-11-20T09:00:00+00:00"
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `404`: Not one of the caller's destinations.

```json
{
  "error": "destination 8a7b6c5d not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `500`: The destination could not be written.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/me/notifications/inbox`

Pages the caller's inbox, newest first.

Access: any signed-in library user, for their own settings, or an
operator session acting as a library user; a plain operator session or
the operator token has none.

**Access:** The operator, or any signed-in user.

**Credentials:** `portalSession` or `operatorSession`

### Parameters

- `cursor` (query) *string* — `next_cursor` of the previous page.
- `limit` (query) *integer (int64)* — Page size (default 50): a whole number, where 0 is read as 1 and anything from 201 up to 18446744073709551615 as 200; a negative or non-numeric value, or one past 18446744073709551615, is refused with a plain-text 400. A page may hold fewer rows than asked when the library's database returns fewer per read.

### Responses

- `200` — One page of the inbox. Body: [`InboxPage`](schemas.md#inboxpage) (`application/json`)
  - `entries` *array of [`InboxEntryJson`](schemas.md#inboxentryjson)*, **required** — Newest first.
  - `unread` *integer (int64)*, **required** — Unread entries in the whole inbox. At least 0.
  - `next_cursor` *string or null* — Pass as `cursor` for the next page; `null` on the last page, where paging stops.
- `400` — The cursor is not a valid cursor; pass back this route's own `next_cursor` (JSON). Or `limit` is not a whole number that fits in 64 bits (plain text, from the query parser). Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/me/notifications/inbox' \
    -b 'bookclerk_portal_session=<portalSession>'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/me/notifications/inbox' `
    -WebSession $session
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/me/notifications/inbox",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/me/notifications/inbox", {
  headers: { Cookie: "bookclerk_portal_session=<portalSession>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/me/notifications/inbox")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: One page of the inbox.

```json
{
  "entries": [
    {
      "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
      "notification_type": "discover:new_book",
      "severity": "info",
      "title": "A new book you might like",
      "text": "The Way of Kings is on Libro.fm.",
      "link_path": "/works/6c1f2e8a",
      "fields": [
        {
          "name": "Narrator",
          "value": "Kate Reading"
        }
      ],
      "created_at": "2026-11-21T10:00:00+00:00",
      "read_at": "2026-11-21T10:05:00+00:00"
    }
  ],
  "unread": 3,
  "next_cursor": "eyJjcmVhdGVkX2F0IjoiMjAyNi0xMS0yMVQxMDowMDowMCswMDowMCIsImlkIjoiMWIyYyJ9"
}
```

Schema:

```json
{
  "type": "object",
  "description": "One page of the inbox.",
  "required": [
    "entries",
    "unread"
  ],
  "properties": {
    "entries": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One inbox entry.",
        "required": [
          "id",
          "notification_type",
          "severity",
          "title",
          "text",
          "fields",
          "created_at"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "Notification id.",
            "example": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e"
          },
          "notification_type": {
            "type": "string",
            "description": "Type id.",
            "example": "discover:new_book"
          },
          "severity": {
            "type": "string",
            "description": "`info`, `warning` or `critical`.",
            "example": "info"
          },
          "title": {
            "type": "string",
            "description": "Title.",
            "example": "A new book you might like"
          },
          "text": {
            "type": "string",
            "description": "Plain-text body.",
            "example": "The Way of Kings is on Libro.fm."
          },
          "link_path": {
            "type": [
              "string",
              "null"
            ],
            "description": "Path inside the library it links to.",
            "example": "/works/6c1f2e8a"
          },
          "fields": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One labelled value.",
              "required": [
                "name",
                "value"
              ],
              "properties": {
                "name": {
                  "type": "string",
                  "description": "Label.",
                  "example": "Narrator"
                },
                "value": {
                  "type": "string",
                  "description": "Value.",
                  "example": "Kate Reading"
                }
              }
            },
            "description": "Labelled values."
          },
          "created_at": {
            "type": "string",
            "description": "When it arrived (RFC 3339).",
            "example": "2026-11-21T10:00:00+00:00"
          },
          "read_at": {
            "type": [
              "string",
              "null"
            ],
            "description": "When the patron read it (RFC 3339); `null` while unread.",
            "example": "2026-11-21T10:05:00+00:00"
          }
        }
      },
      "description": "Newest first."
    },
    "unread": {
      "type": "integer",
      "format": "int64",
      "description": "Unread entries in the whole inbox.",
      "example": 3,
      "minimum": 0
    },
    "next_cursor": {
      "type": [
        "string",
        "null"
      ],
      "description": "Pass as `cursor` for the next page; `null` on the last page, where\npaging stops.",
      "example": "eyJjcmVhdGVkX2F0IjoiMjAyNi0xMS0yMVQxMDowMDowMCswMDowMCIsImlkIjoiMWIyYyJ9"
    }
  }
}
```

Status `400`: The cursor is not a valid cursor; pass back this route's own `next_cursor` (JSON). Or `limit` is not a whole number that fits in 64 bits (plain text, from the query parser).

```json
{
  "error": "invalid page cursor"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/me/notifications/inbox/read`

Marks one inbox entry, or all of them, read.

Access: any signed-in library user, for their own settings, or an
operator session acting as a library user; a plain operator session or
the operator token has none.

**Access:** The operator, or any signed-in user.

**Credentials:** `portalSession` or `operatorSession`

### Request body

`application/json`: [`ReadBody`](schemas.md#readbody)

- `notification_id` *string or null* — One notification to mark read; absent or `null` marks the whole inbox read.

### Responses

- `200` — What was marked. Body: [`ReadMarked`](schemas.md#readmarked) (`application/json`)
  - `marked` *integer (int64)*, **required** — Entries that were unread and are now read. At least 0.
- `400` — The body is not syntactically valid JSON. Body: string (`text/plain`)
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `404` — The notification is not in the caller's inbox. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `500` — The inbox could not be written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/me/notifications/inbox/read' \
    -X POST \
    -b 'bookclerk_portal_session=<portalSession>' \
    -H 'Origin: http://127.0.0.1:8787' \
    -H 'Content-Type: application/json' \
    -d '{}'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/me/notifications/inbox/read' `
    -Method Post `
    -WebSession $session `
    -Headers @{ Origin = 'http://127.0.0.1:8787' } `
    -ContentType 'application/json' `
    -Body '{}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/me/notifications/inbox/read",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>", "Origin": "http://127.0.0.1:8787"},
    json={},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/me/notifications/inbox/read", {
  method: "POST",
  headers: { Cookie: "bookclerk_portal_session=<portalSession>", Origin: "http://127.0.0.1:8787", "Content-Type": "application/json" },
  body: JSON.stringify({}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/me/notifications/inbox/read")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .header("Origin", "http://127.0.0.1:8787")
    .json(&serde_json::json!({}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: What was marked.

```json
{
  "marked": 1
}
```

Schema:

```json
{
  "type": "object",
  "description": "How many entries a read marked.",
  "required": [
    "marked"
  ],
  "properties": {
    "marked": {
      "type": "integer",
      "format": "int64",
      "description": "Entries that were unread and are now read.",
      "example": 1,
      "minimum": 0
    }
  }
}
```

Status `400`: The body is not syntactically valid JSON.

```text
Failed to parse the request body as JSON: expected value at line 1 column 1
```

Schema:

A `text/plain` body: a string.

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `404`: The notification is not in the caller's inbox.

```json
{
  "error": "notification 1b2c3d4e not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: notification_id: invalid type: integer `1`, expected a string at line 1 column 20
```

Schema:

A `text/plain` body: a string.

Status `500`: The inbox could not be written.

```json
{
  "error": "the library could not be read or changed"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.
