# bookclerkd_core::consent_scopes

How the web API shows the consent scopes of a plugin request.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ConsentScopeView`](#consentscopeview) | struct | One consent scope a plugin asks for, as the consent screens show it. |
| [`consent_scopes`](#consent_scopes) | function | The scopes `request` asks for, in scope order. |

## Structs

### ConsentScopeView

```rust
pub struct ConsentScopeView {
    pub scope: String,
    pub sentence: String,
    pub sensitive: bool,
    pub required: bool,
    pub extends: Option<String>,
    pub reasons: Vec<String>,
    pub events: Vec<String>,
}
```

One consent scope a plugin asks for, as the consent screens show it.

**Fields**

- `scope`: The scope's name, sent back to approve it.
- `sentence`: What it allows, as a sentence that starts with a verb.
- `sensitive`: True when it covers what patrons do, or names someone.
- `required`: True when the plugin cannot run without it.
- `extends`: The scope this one adds who the event is about to; approving it
  needs that one too. Absent for a scope that names nobody.
- `reasons`: The plugin author's reasons, from `plugin.toml`.
- `events`: Event types the scope lets through.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

## Functions

### consent_scopes

```rust
pub fn consent_scopes(request: &PluginGrant) -> Vec<ConsentScopeView>
```

The scopes `request` asks for, in scope order.

Built from the scopes themselves, so one that arrived without a matching
description (from another library's grant) is still shown.
