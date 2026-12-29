# bookclerk_plugin_abi::sign_in

Sans-IO rules for the browser sign-in the host serves on the library's
own origin (`SignInOffer`, `ContentSource.loginRequest`).

The host serves a storefront's sign-in pages under a path it chose and
hands each browser request to the guest. These checks decide what of the
browser's request the guest sees and what of the guest's answer the
browser gets. They run over plain values so the fuzz target and the unit
tests drive the code the host runs.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ServedSignIn`](#servedsignin) | struct | The part of a guest's `SignInResponse` the host serves. |
| [`SubmittedForm`](#submittedform) | struct | A form of the host's page as the browser sent it. |
| [`check_sign_in_path`](#check_sign_in_path) | function | Checks the path the host offers (`SignInOffer.path`). |
| [`is_under_sign_in_path`](#is_under_sign_in_path) | function | True when `target` (path and query in origin form) is the sign-in path itself or lies under it. |
| [`sign_in_url_ok`](#sign_in_url_ok) | function | True when the guest may send the browser to `url`: the sign-in path or a path under it, or an absolute `https://` URL (the provider's own page). |
| [`forwarded_request_headers`](#forwarded_request_headers) | function | Picks the browser request header fields the guest may see. |
| [`check_sign_in_target`](#check_sign_in_target) | function | Checks a browser request target before the host forwards it. |
| [`check_sign_in_form`](#check_sign_in_form) | function | Checks a form the guest asks the host to show (`SignInResponse.form`). |
| [`check_sign_in_response`](#check_sign_in_response) | function | Checks a guest's answer to one sign-in request and keeps what the host serves. |
| [`SIGN_IN_CSP`](#sign_in_csp) | constant | Content-Security-Policy of every page the host serves for a sign-in. |
| [`SIGN_IN_SECURITY_HEADERS`](#sign_in_security_headers) | constant | Response headers the host sets on every sign-in answer, after the guest's: the policy above, no referrer (the path carries the token), no content sniffing and no caching. |
| [`SIGN_IN_OTHER_FIELD`](#sign_in_other_field) | constant | Name the second button of a `SignInForm` sends, which no field may use. |
| [`SIGN_IN_USERNAME_PREFIX`](#sign_in_username_prefix) | constant | What the name of a username field starts with on the page the host writes for a `SignInForm`. A plugin's own names hold no `.`, so a submitted form tells which values are credentials whatever the plugin called them. |
| [`SIGN_IN_PASSWORD_PREFIX`](#sign_in_password_prefix) | constant | As `SIGN_IN_USERNAME_PREFIX`, for a password field. |

## Structs

### ServedSignIn

```rust
pub struct ServedSignIn {
    pub status: u16,
    pub headers: Vec<OriginHeader>,
    pub body: Vec<u8>,
    pub finished: bool,
    pub form: Option<SignInForm>,
}
```

The part of a guest's [`SignInResponse`](../bookclerk_plugin_abi_wire/generated.md#signinresponse) the host serves.

**Fields**

- `status`: HTTP status code, 200 to 599.
- `headers`: The kept fields (`content-type`, `location`), names lowercase; the
  host adds [`SIGN_IN_SECURITY_HEADERS`](#sign_in_security_headers) after them.
- `body`: The body, at most `maxSignInResponseBodyBytes`.
- `finished`: Whether the browser's part is over; the host then serves its own
  finish page rather than `headers` and `body`.
- `form`: The form the host shows rather than `headers` and `body`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### SubmittedForm

```rust
pub struct SubmittedForm {
    pub fields: Vec<(String, String)>,
    pub username: Option<String>,
    pub passwords: Vec<String>,
}
```

A form of the host's page as the browser sent it.

**Fields**

- `fields`: The fields under the plugin's names, without those left out.
- `username`: The first username sent.
- `passwords`: The passwords sent, without empty ones.

#### SubmittedForm::read

```rust
pub fn read(body: &[u8]) -> Option<Self>
```

Reads `body` when it is a form of the host's page.

The second button sends the browser on without signing in here, so
with it the credentials a browser filled in are left out.

#### SubmittedForm::into_body

```rust
pub fn into_body(self) -> Vec<u8>
```

The body the plugin gets, with its own field names.

## Functions

### check_sign_in_path

```rust
pub fn check_sign_in_path(path: &str) -> Result<()>
```

Checks the path the host offers (`SignInOffer.path`).

#### Errors

`PluginError::invalid_params` when the path is empty, longer than
`maxSignInPathBytes`, not origin form, ends in `/`, or carries a query.

### is_under_sign_in_path

```rust
pub fn is_under_sign_in_path(target: &str, path: &str) -> bool
```

True when `target` (path and query in origin form) is the sign-in path
itself or lies under it.

#### Arguments

* `target` - Path and optional query.
* `path` - The offered sign-in path.

### sign_in_url_ok

```rust
pub fn sign_in_url_ok(url: &str, path: &str) -> bool
```

True when the guest may send the browser to `url`: the sign-in path or a
path under it, or an absolute `https://` URL (the provider's own page).

#### Arguments

* `url` - The `loginStart` URL or a `location` header.
* `path` - The offered sign-in path.

### forwarded_request_headers

```rust
pub fn forwarded_request_headers<'a>(
    headers: impl IntoIterator<Item = (&'a str, &'a [u8])>,
) -> Vec<OriginHeader>
```

Picks the browser request header fields the guest may see.

Drops credentials, the authority, forwarding and connection fields,
names that are not HTTP tokens and values that are not visible ASCII;
stops at `maxSignInHeaders` fields or `maxSignInHeaderBytes`.

#### Arguments

* `headers` - The browser's fields, in order, as name and raw value.

#### Returns

The fields to forward, names lowercase.

### check_sign_in_target

```rust
pub fn check_sign_in_target(target: &str, path: &str) -> Result<()>
```

Checks a browser request target before the host forwards it.

#### Errors

`PluginError::invalid_params` when it is longer than
`maxSignInTargetBytes` or not under the sign-in path.

### check_sign_in_form

```rust
pub fn check_sign_in_form(form: &SignInForm, path: &str) -> Result<()>
```

Checks a form the guest asks the host to show (`SignInResponse.form`).

#### Arguments

* `form` - The guest's form.
* `path` - The offered sign-in path.

#### Errors

`PluginError::invalid_params` when the form posts outside the sign-in
path, a text is longer than `maxSignInFormTextBytes` or holds a control
character, a label is empty, the fields break their count, name or kind
rules, or a password field carries a value. Values are never echoed.

### check_sign_in_response

```rust
pub fn check_sign_in_response(
    response: SignInResponse,
    path: &str,
) -> Result<ServedSignIn>
```

Checks a guest's answer to one sign-in request and keeps what the host
serves.

#### Arguments

* `response` - The guest's answer.
* `path` - The offered sign-in path.

#### Returns

The status, the kept headers, the body and whether the sign-in is over.

#### Errors

`PluginError::invalid_params` when the status is outside 200 to 599,
the body is longer than `maxSignInResponseBodyBytes`, the headers break
the count, size or syntax rules, a `location` leads anywhere but under
the sign-in path or to an `https://` URL, or there is more than one form
or one [`check_sign_in_form`](#check_sign_in_form) refuses. Values are never echoed.

## Constants

### SIGN_IN_CSP

```rust
pub const SIGN_IN_CSP: &str = "sandbox allow-scripts allow-forms allow-popups \
     allow-popups-to-escape-sandbox allow-top-navigation-by-user-activation; \
     default-src https: data: blob: 'unsafe-inline' 'unsafe-eval'; \
     form-action 'self' https:; base-uri 'none'; object-src 'none'; \
     frame-ancestors 'none'";
```

Content-Security-Policy of every page the host serves for a sign-in.

`sandbox` without `allow-same-origin` gives the page an opaque origin:
its scripts cannot read the library's cookies or storage, and requests
it makes to the library are cross-site, so they carry no session. The
storefront's own pages (or a proxied store's, with scripts, styles and
images from the store) still render, run scripts and post forms back
under the sign-in path. No other site may frame the page.

### SIGN_IN_SECURITY_HEADERS

```rust
pub const SIGN_IN_SECURITY_HEADERS: &[(&str, &str)] = _;
```

Response headers the host sets on every sign-in answer, after the
guest's: the policy above, no referrer (the path carries the token), no
content sniffing and no caching.

### SIGN_IN_OTHER_FIELD

```rust
pub const SIGN_IN_OTHER_FIELD: &str = "other";
```

Name the second button of a [`SignInForm`](../bookclerk_plugin_abi_wire/generated.md#signinform) sends, which no field may use.

### SIGN_IN_USERNAME_PREFIX

```rust
pub const SIGN_IN_USERNAME_PREFIX: &str = "username.";
```

What the name of a username field starts with on the page the host writes for a
[`SignInForm`](../bookclerk_plugin_abi_wire/generated.md#signinform). A plugin's
own names hold no `.`, so a submitted form tells which values are
credentials whatever the plugin called them.

### SIGN_IN_PASSWORD_PREFIX

```rust
pub const SIGN_IN_PASSWORD_PREFIX: &str = "password.";
```

As [`SIGN_IN_USERNAME_PREFIX`](#sign_in_username_prefix), for a password field.
