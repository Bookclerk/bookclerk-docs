# bookclerkd_auth::connected_services

Connected services: the outside accounts a patron linked to themselves
for a plugin, and what plugins lately changed for them.

A plugin that serves people elsewhere, such as a chat bot, asks for a
one-time address (`env.PATRONS.linkUrl`) and hands it to the person. The
address opens the web app's consent page with its token in the fragment;
the page reads what is asked and confirms it here, as the signed-in
patron. From then on the plugin acts for the patron when that outside
account asks it to, within the scopes an Administrator approved.

The token travels only in request bodies, so no log or history of the
server or a proxy holds it.

A plugin can also take link codes (`docs/adr/plugin-link-codes.md`): the
patron reads a code here and types it where the plugin serves them. An
Administrator makes the library's code the same way, for what the plugin
serves to everyone.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ConnectedAccount`](#connectedaccount) | struct | An outside account linked to the caller. |
| [`PluginChangeView`](#pluginchangeview) | struct | What a plugin changed for the caller; the same change made again counts on one entry. |
| [`LinkCodeOffer`](#linkcodeoffer) | struct | A plugin that takes link codes now. |
| [`ConnectedServices`](#connectedservices) | struct | `GET /api/me/connected-services` answer. |
| [`LinkTokenBody`](#linktokenbody) | struct | The token of a link address, from the page's fragment. |
| [`PendingLinkView`](#pendinglinkview) | struct | What a link address asks the caller to confirm. |
| [`RemoveLinkBody`](#removelinkbody) | struct | Which link to remove. |
| [`LinkCodeBody`](#linkcodebody) | struct | Which plugin a code is for. |
| [`LinkCodeView`](#linkcodeview) | struct | A link code just made. |
| [`LibraryLinkCodes`](#librarylinkcodes) | struct | `GET /api/plugins/link-codes` answer. |

## Structs

### ConnectedAccount

```rust
pub struct ConnectedAccount {
    /* private fields */
}
```

An outside account linked to the caller.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### PluginChangeView

```rust
pub struct PluginChangeView {
    /* private fields */
}
```

What a plugin changed for the caller; the same change made again counts
on one entry.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### LinkCodeOffer

```rust
pub struct LinkCodeOffer {
    /* private fields */
}
```

A plugin that takes link codes now.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### ConnectedServices

```rust
pub struct ConnectedServices {
    /* private fields */
}
```

`GET /api/me/connected-services` answer.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### LinkTokenBody

```rust
pub struct LinkTokenBody {
    /* private fields */
}
```

The token of a link address, from the page's fragment.

Implements: `ComposeSchema`, `Deserialize<'de>`, `ToSchema`

### PendingLinkView

```rust
pub struct PendingLinkView {
    /* private fields */
}
```

What a link address asks the caller to confirm.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### RemoveLinkBody

```rust
pub struct RemoveLinkBody {
    /* private fields */
}
```

Which link to remove.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### LinkCodeBody

```rust
pub struct LinkCodeBody {
    /* private fields */
}
```

Which plugin a code is for.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### LinkCodeView

```rust
pub struct LinkCodeView {
    /* private fields */
}
```

A link code just made.

Implements: `ComposeSchema`, `Serialize`, `ToSchema`

### LibraryLinkCodes

```rust
pub struct LibraryLinkCodes {
    /* private fields */
}
```

`GET /api/plugins/link-codes` answer.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`
