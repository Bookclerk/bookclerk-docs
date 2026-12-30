# bookclerk_theme

Bookclerk's theme format.

A theme is data: a `theme.json` with colours for named roles, font
names, corner and spacing choices, and up to two PNG logos. This crate
checks one ([`ThemeSource::parse`](#themesourceparse)), fills what it leaves out from the
classic theme, and freezes the result as a [`Theme`](#theme) with a
content-derived [`ThemeRevision`](#themerevision-1). A frozen theme compiles to the web
app's style sheet ([`Theme::web_css`](#themeweb_css)) and to the plain values an email
needs ([`Theme::email`](#themeemail)).

Nothing a theme's author wrote reaches a style sheet as text: colours
are parsed to three bytes, fonts to checked names, and choices to
enums, and both outputs are written from those values. A theme can
therefore carry no selector, URL, script or import.

Everything but [`PackagedTheme::read`](#packagedthemeread) is sans-IO, so the host, the
packager's check and the fuzzer run the same code. The format is described in
`docs/plugins/themes.md`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Rgb`](#rgb) | struct | An opaque sRGB colour, written `#rrggbb`. |
| [`EmailTheme`](#emailtheme) | struct | The values an email is drawn with. |
| [`Logos`](#logos) | struct | A theme's logos, which replace Bookclerk's own in the top bar and in email. |
| [`Theme`](#theme) | struct | A checked theme with every value filled in. It never changes: a new package version makes a new one with another `ThemeRevision`. |
| [`ThemeRevision`](#themerevision-1) | struct | Content-derived id of a frozen theme: the SHA-256 of `Theme::to_json`, in lower-case hex. |
| [`ThemeSource`](#themesource) | struct | A checked `theme.json` whose logo files have not been read yet. |
| [`ThemeError`](#themeerror) | struct | A refused theme: where in the document, and what is wrong there. |
| [`FontStack`](#fontstack) | struct | An ordered list of font family names, ending in a generic one. |
| [`PackagedTheme`](#packagedtheme) | struct | A theme with the package files it was read from. |
| [`Logo`](#logo) | struct | A logo that passed the check, with its size read from the file. |
| [`EmailPalette`](#emailpalette) | struct | An email's colours. |
| [`Palette`](#palette) | struct | The colours of one mode (light or dark). |
| [`PlayerPalette`](#playerpalette) | struct | The players' colours. |
| [`LogoSlot`](#logoslot) | enum | Which mode a logo is for. |
| [`ThemeProblem`](#themeproblem) | enum | The rule a theme broke. |
| [`FontProblem`](#fontproblem) | enum | Why a font stack was refused. |
| [`PackageError`](#packageerror) | enum | Why a package's theme could not be used. |
| [`LogoProblem`](#logoproblem) | enum | Why a logo was refused. |
| [`ColorRole`](#colorrole) | enum | A colour role of the light or the dark palette. |
| [`Corners`](#corners) | enum | How round corners are, in the web app and in email. |
| [`EmailRole`](#emailrole) | enum | A colour role of an email. |
| [`PlayerRole`](#playerrole) | enum | A colour role of the players, which stay dark in both modes. |
| [`Spacing`](#spacing) | enum | How much room the web app leaves around things. |
| [`classic_web_css`](#classic_web_css) | function | The classic theme as the block built into the web app's own style sheet (`ui/src/theme.generated.css`). |
| [`json_schema`](#json_schema) | function | The JSON Schema of `theme.json`, for editors. It can't express the contrast rules; `bookclerk-plugin check` applies them. |
| [`MAX_THEME_BYTES`](#max_theme_bytes) | constant | Longest `theme.json`, in bytes. |
| [`MAX_THEME_NAME_CHARS`](#max_theme_name_chars) | constant | Longest theme name and logo description, in characters. |
| [`SCHEMA_VERSION`](#schema_version) | constant | The theme format this crate reads and writes. |
| [`MAX_FAMILIES`](#max_families) | constant | Most families in one stack. |
| [`MAX_FAMILY_LEN`](#max_family_len) | constant | Longest family name, in characters. |
| [`MAX_LOGO_ASPECT`](#max_logo_aspect) | constant | Most times wider than high a logo may be, so it fits a phone's top bar. |
| [`MAX_LOGO_BYTES`](#max_logo_bytes) | constant | Largest logo file, in bytes. |
| [`MAX_LOGO_SIDE`](#max_logo_side) | constant | Largest logo width or height, in pixels. |
| [`MIN_LOGO_HEIGHT`](#min_logo_height) | constant | Smallest logo height, in pixels: it is drawn about 30 high. |
| [`SCRIM_OPACITY`](#scrim_opacity) | constant | Allowed scrim opacity, in percent: enough to set a dialog apart, never hiding the page entirely. |

## Structs

### Rgb

```rust
pub struct Rgb {
    /* private fields */
}
```

An opaque sRGB colour, written `#rrggbb`.

Themes have no other colour syntax: a value that is not six hex digits
after a `#` never reaches a style sheet or an email.

#### Rgb::new

```rust
pub const fn new(r: u8, g: u8, b: u8) -> Self
```

Builds a colour from its channels.

#### Rgb::from_hex

```rust
pub const fn from_hex(value: u32) -> Self
```

Builds a colour from `0xrrggbb`; higher bits are ignored.

#### Rgb::parse

```rust
pub fn parse(text: &str) -> Option<Self>
```

Reads `#rrggbb`, in either letter case.

##### Returns

The colour, or `None` for any other text (short forms, names, alpha
and functions included).

#### Rgb::luminance

```rust
pub fn luminance(self) -> f64
```

Relative luminance as WCAG 2 defines it, 0 (black) to 1 (white).

#### Rgb::contrast

```rust
pub fn contrast(self, other: Self) -> f64
```

WCAG contrast ratio with `other`, 1 to 21, in either order.

#### Rgb::faded_contrast

```rust
pub fn faded_contrast(self, share: f64, surface: Self) -> f64
```

Contrast of this colour, drawn at `share` opacity (0 to 1) over
`surface`, with that surface.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Hash`, `PartialEq`

### EmailTheme

```rust
pub struct EmailTheme {
    pub palette: EmailPalette,
    pub heading_font: FontStack,
    pub body_font: FontStack,
}
```

The values an email is drawn with.

**Fields**

- `palette`: Colours.
- `heading_font`: Headings; only fonts a mail client already has are used.
- `body_font`: Everything else.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Logos

```rust
pub struct Logos {
    /* private fields */
}
```

A theme's logos, which replace Bookclerk's own in the top bar and in
email.

#### Logos::get

```rust
pub fn get(&self, slot: LogoSlot) -> &Logo
```

The logo for one mode.

#### Logos::alt

```rust
pub fn alt(&self) -> &str
```

What the logo says.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Theme

```rust
pub struct Theme {
    /* private fields */
}
```

A checked theme with every value filled in. It never changes: a new
package version makes a new one with another [`ThemeRevision`](#themerevision-1).

#### Theme::web_css

```rust
pub fn web_css(&self) -> String
```

The style sheet that puts this theme over the one built into the web
app: Tailwind's theme variables for the light mode, then the dark
mode's.

The doubled `:root` outranks the built-in rules wherever the browser
places this sheet, so a page never shows a mix of both.

#### Theme::classic

```rust
pub fn classic() -> Self
```

Bookclerk's own look: the one used when no theme is chosen, and when
the chosen one can't be read.

#### Theme::name

```rust
pub fn name(&self) -> &str
```

Name shown to people.

#### Theme::light

```rust
pub fn light(&self) -> &Palette
```

Light mode's colours.

#### Theme::dark

```rust
pub fn dark(&self) -> &Palette
```

Dark mode's colours.

#### Theme::player

```rust
pub fn player(&self) -> &PlayerPalette
```

The players' colours.

#### Theme::heading_font

```rust
pub fn heading_font(&self) -> &FontStack
```

The web app's heading font.

#### Theme::body_font

```rust
pub fn body_font(&self) -> &FontStack
```

The web app's font for everything else.

#### Theme::corners

```rust
pub fn corners(&self) -> Corners
```

Corner choice, for the web app and email.

#### Theme::spacing

```rust
pub fn spacing(&self) -> Spacing
```

Spacing choice, for the web app.

#### Theme::email

```rust
pub fn email(&self) -> &EmailTheme
```

The values an email is drawn with; its corners are
[`Corners::email_px`](#cornersemail_px) of [`Self::corners`](#themecorners) and its logo the light
one of [`Self::logos`](#themelogos).

#### Theme::logos

```rust
pub fn logos(&self) -> Option<&Logos>
```

The logos, when the theme brings its own.

#### Theme::revision

```rust
pub fn revision(&self) -> ThemeRevision
```

The theme's id.

#### Theme::to_json

```rust
pub fn to_json(&self) -> String
```

The frozen document: `theme.json`'s shape with every value present,
the name, and each logo as its file's SHA-256. The same theme always
gives the same bytes.

#### Theme::from_json

```rust
pub fn from_json(
    bytes: &[u8],
    revision: &ThemeRevision,
    logo: impl FnMut(LogoSlot) -> Option<Vec<u8>>,
) -> Result<Self, ThemeError>
```

Reads a frozen document back, with every check a package's theme
passes, so a changed row never reaches a page.

##### Arguments

* `bytes` - What [`Self::to_json`](#themeto_json) wrote.
* `revision` - The id it was stored under.
* `logo` - Returns the stored logo file of a slot.

##### Errors

A [`ThemeError`](#themeerror) when the document breaks a rule, a logo is missing,
or either does not match its digest.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### ThemeRevision

```rust
pub struct ThemeRevision(/* private */);
```

Content-derived id of a frozen theme: the SHA-256 of
[`Theme::to_json`](#themeto_json), in lower-case hex.

#### ThemeRevision::parse

```rust
pub fn parse(text: &str) -> Option<Self>
```

Reads a revision from text.

##### Returns

The revision, or `None` unless the text is 64 lower-case hex digits.

#### ThemeRevision::as_str

```rust
pub fn as_str(&self) -> &str
```

The hex digits.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### ThemeSource

```rust
pub struct ThemeSource {
    /* private fields */
}
```

A checked `theme.json` whose logo files have not been read yet.

#### ThemeSource::parse

```rust
pub fn parse(bytes: &[u8]) -> Result<Self, ThemeError>
```

Checks a package's `theme.json`.

Values the document leaves out come from the classic theme, except
that email colours and fonts follow the document's own light colours
and fonts when it sets any. The contrast rules apply to the filled-in
result.

##### Errors

A [`ThemeError`](#themeerror) naming the first value that breaks a rule.

#### ThemeSource::logo_paths

```rust
pub fn logo_paths(&self) -> Vec<&str>
```

Package paths of the logo files, each named once.

#### ThemeSource::freeze

```rust
pub fn freeze(
    self,
    name: &str,
    read: impl FnMut(&str) -> Option<Vec<u8>>,
) -> Result<Theme, ThemeError>
```

Reads the logo files and freezes the theme under its display name.

##### Arguments

* `name` - The plugin's name, shown to people.
* `read` - Returns a package file by its path, or `None` when it is
  not there. A reader should stop at [`crate::MAX_LOGO_BYTES`](#max_logo_bytes) plus
  one byte.

##### Errors

A [`ThemeError`](#themeerror) for a bad name or a missing or refused logo.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### ThemeError

```rust
pub struct ThemeError {
    pub path: String,
    pub problem: ThemeProblem,
}
```

A refused theme: where in the document, and what is wrong there.

**Fields**

- `path`: Dotted path of the value (`light.accentText`); empty for the
  document as a whole.
- `problem`: The broken rule.

Implements: `Clone`, `Debug`, `Display`, `Error`, `PartialEq`

### FontStack

```rust
pub struct FontStack(/* private */);
```

An ordered list of font family names, ending in a generic one.

#### FontStack::new

```rust
pub fn new(families: Vec<String>) -> Result<Self, FontProblem>
```

Checks and keeps a list of family names.

##### Errors

A [`FontProblem`](#fontproblem) naming the broken rule.

#### FontStack::families

```rust
pub fn families(&self) -> &[String]
```

The family names, in order.

#### FontStack::css

```rust
pub fn css(&self) -> String
```

The stack as a `font-family` value for an email's inline style.

#### FontStack::web_css

```rust
pub fn web_css(&self) -> String
```

The stack as a `font-family` value for the web app, with the stand-in
face after each bundled web font.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### PackagedTheme

```rust
pub struct PackagedTheme {
    pub theme: Theme,
    pub files: Vec<String>,
}
```

A theme with the package files it was read from.

**Fields**

- `theme`: The frozen theme.
- `files`: Paths of the document and its logos, relative to the package, for an
  archive to hold.

#### PackagedTheme::read

```rust
pub fn read(root: &Path, file: &str, name: &str) -> Result<Self, PackageError>
```

Reads and checks a package's theme.

Every read is bounded by the format's own limit, and a link anywhere
on the way to a file is refused, so nothing outside the package is
read whatever the document says.

##### Arguments

* `root` - The package's folder.
* `file` - `[theme].file` of its validated `plugin.toml`; logo paths
  are relative to `root` too.
* `name` - The plugin's name, which becomes the theme's.

##### Errors

A [`PackageError`](#packageerror) naming the file and what is wrong.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Logo

```rust
pub struct Logo {
    /* private fields */
}
```

A logo that passed the check, with its size read from the file.

#### Logo::new

```rust
pub fn new(bytes: Vec<u8>) -> Result<Self, LogoProblem>
```

Checks a PNG and keeps it.

Walks every chunk: header first, each checksum right, only the
format's own critical chunks, image data present, nothing after the
end. The pixels are not decoded.

##### Errors

A [`LogoProblem`](#logoproblem) naming the broken rule.

#### Logo::bytes

```rust
pub fn bytes(&self) -> &[u8]
```

The PNG file.

#### Logo::width

```rust
pub fn width(&self) -> u32
```

Width in pixels.

#### Logo::height

```rust
pub fn height(&self) -> u32
```

Height in pixels.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### EmailPalette

```rust
pub struct EmailPalette(/* private */);
```

An email's colours.

#### EmailPalette::get

```rust
pub fn get(&self, role: EmailRole) -> Rgb
```

The colour of one role.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Palette

```rust
pub struct Palette {
    /* private fields */
}
```

The colours of one mode (light or dark).

#### Palette::get

```rust
pub fn get(&self, role: ColorRole) -> Rgb
```

The colour of one role.

#### Palette::scrim_opacity

```rust
pub fn scrim_opacity(&self) -> u8
```

The scrim's opacity in percent.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### PlayerPalette

```rust
pub struct PlayerPalette(/* private */);
```

The players' colours.

#### PlayerPalette::get

```rust
pub fn get(&self, role: PlayerRole) -> Rgb
```

The colour of one role.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Enums

### LogoSlot

```rust
pub enum LogoSlot {
    Light,
    Dark,
}
```

Which mode a logo is for.

**Variants**

- `Light`: Shown on light surfaces, and in email.
- `Dark`: Shown on dark surfaces.

#### LogoSlot::ALL

```rust
pub const ALL: [Self; 2] = _
```

Both slots.

#### LogoSlot::key

```rust
pub const fn key(self) -> &'static str
```

The slot's key in `theme.json`.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

### ThemeProblem

```rust
pub enum ThemeProblem {
    TooLarge,
    Syntax,
    SchemaVersion,
    UnknownKey,
    Missing,
    Type(&'static str),
    Color,
    Value(&'static str),
    Font(FontProblem),
    LogoPath,
    Logo(LogoProblem),
    Contrast { with: String, found: f64, needed: f64 },
}
```

The rule a theme broke.

**Variants**

- `TooLarge`: The file is longer than [`crate::MAX_THEME_BYTES`](#max_theme_bytes).
- `Syntax`: Not JSON.
- `SchemaVersion`: Written for a format version this build does not read.
- `UnknownKey`: A key the format does not have.
- `Missing`: A required key is absent.
- `Type`: A value of the wrong JSON type.
- `Color`: Not a `#rrggbb` colour.
- `Value`: Not one of the listed choices, or outside the allowed range.
- `Font`: A refused font stack.
- `LogoPath`: A logo path that could leave the package or is not a PNG's.
- `Logo`: A refused logo file.
- `Contrast`: Two colours are too close to read.
  - `with`: Dotted path of the other colour.
  - `found`: The contrast the two have.
  - `needed`: The least contrast this pair may have.

#### ThemeProblem::code

```rust
pub fn code(&self) -> &'static str
```

Stable name of the rule, shared with the TypeScript and Python
checks.

Implements: `Clone`, `Debug`, `Display`, `Error`, `From<FontProblem>`, `From<LogoProblem>`, `PartialEq`

### FontProblem

```rust
pub enum FontProblem {
    Count,
    Name,
    Generic,
}
```

Why a font stack was refused.

**Variants**

- `Count`: Empty, or more than [`MAX_FAMILIES`](#max_families).
- `Name`: A name holds a character other than letters, digits, spaces and
  hyphens, is too long, or is a CSS keyword.
- `Generic`: The last name is not a generic family.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Error`, `From<FontProblem>`, `PartialEq`

### PackageError

```rust
pub enum PackageError {
    Read { path: PathBuf, source: Error },
    Theme { file: String, error: ThemeError },
}
```

Why a package's theme could not be used.

**Variants**

- `Read`: A file is missing, is a link, or can't be read.
  - `path`: Path relative to the package.
  - `source`: The system's reason.
- `Theme`: The document or a logo breaks a rule of the format.
  - `file`: The theme document's path in the package.
  - `error`: The broken rule.

Implements: `Debug`, `Display`, `Error`

### LogoProblem

```rust
pub enum LogoProblem {
    TooLarge,
    Malformed,
    Animated,
    Dimensions,
}
```

Why a logo was refused.

**Variants**

- `TooLarge`: Longer than [`MAX_LOGO_BYTES`](#max_logo_bytes).
- `Malformed`: Not a PNG, or its chunks are damaged, out of place or not allowed.
- `Animated`: An animated PNG.
- `Dimensions`: Too small, too large or too wide.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Error`, `From<LogoProblem>`, `PartialEq`

### ColorRole

```rust
pub enum ColorRole {
    Page,
    Bar,
    Card,
    CardInset,
    Control,
    Panel,
    PanelStrong,
    Text,
    TextSoft,
    Accent,
    AccentText,
    Attention,
    AttentionText,
    AttentionOnText,
    Scrim,
}
```

A colour role of the light or the dark palette.

**Variants**

- `Page`: The page behind everything, and text on a filled button.
- `Bar`: The top bar and the menu.
- `Card`: A card on the page.
- `CardInset`: A tinted panel inside a card, or a hovered row.
- `Control`: A control on a card, such as a field.
- `Panel`: A tinted section of the page.
- `PanelStrong`: A stronger tint: a cover's placeholder, a selected section.
- `Text`: Text, icons and the fill of a primary button; at part opacity also
  quieter text and hairlines.
- `TextSoft`: Softer text, and a primary button under the pointer.
- `Accent`: Fills, focus rings and progress that say "on" or "going well".
- `AccentText`: The accent as text.
- `Attention`: Fills that ask for attention: errors, warnings, alarms.
- `AttentionText`: The attention colour as text.
- `AttentionOnText`: The attention colour on a primary button's fill.
- `Scrim`: What dims the page behind a dialog, at the palette's scrim opacity.

#### ColorRole::ALL

```rust
pub const ALL: [Self; 15] = _
```

Every role, in the order [`Palette`](#palette) stores them.

#### ColorRole::key

```rust
pub const fn key(self) -> &'static str
```

The role's key in `theme.json`.

#### ColorRole::css_variable

```rust
pub const fn css_variable(self) -> &'static str
```

The Tailwind theme variable the web app reads the role from.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

### Corners

```rust
pub enum Corners {
    Square,
    Subtle,
    Rounded,
    Round,
}
```

How round corners are, in the web app and in email.

**Variants**

- `Square`: Sharp corners.
- `Subtle`: Half the classic radius.
- `Rounded`: The classic radius.
- `Round`: One and a half times the classic radius.

#### Corners::ALL

```rust
pub const ALL: [Self; 4] = _
```

Every choice.

#### Corners::key

```rust
pub const fn key(self) -> &'static str
```

The choice's name in `theme.json`.

#### Corners::radii

```rust
pub fn radii(self) -> [(&'static str, u32); 7]
```

Tailwind's radius variables with their values in thousandths of a
rem.

#### Corners::email_px

```rust
pub const fn email_px(self) -> u8
```

The corner radius of an email's cards and button, in pixels.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

### EmailRole

```rust
pub enum EmailRole {
    Page,
    Card,
    Panel,
    Text,
    MutedText,
    Accent,
    Line,
    ButtonBackground,
    ButtonText,
}
```

A colour role of an email.

**Variants**

- `Page`: Behind the message.
- `Card`: The card that holds the message.
- `Panel`: The introduction panel under the card.
- `Text`: Text and links.
- `MutedText`: The sender's name and the footer.
- `Accent`: The rule across the card's top.
- `Line`: Hairlines between table rows.
- `ButtonBackground`: The button's fill.
- `ButtonText`: The button's label.

#### EmailRole::ALL

```rust
pub const ALL: [Self; 9] = _
```

Every role, in the order [`EmailPalette`](#emailpalette) stores them.

#### EmailRole::key

```rust
pub const fn key(self) -> &'static str
```

The role's key in `theme.json`.

#### EmailRole::from_light

```rust
pub const fn from_light(self) -> ColorRole
```

The light palette's role an omitted email colour is taken from.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

### PlayerRole

```rust
pub enum PlayerRole {
    Page,
    Bar,
    Panel,
    Text,
    TextSoft,
    Accent,
    Mark,
}
```

A colour role of the players, which stay dark in both modes.

**Variants**

- `Page`: Behind the full-page player.
- `Bar`: The small player at the bottom of the page.
- `Panel`: What opens over a player: chapters, speed, the queue.
- `Text`: Text and controls.
- `TextSoft`: Quieter text.
- `Accent`: What has been heard, and the active control.
- `Mark`: Bookmarks on the timeline.

#### PlayerRole::ALL

```rust
pub const ALL: [Self; 7] = _
```

Every role, in the order [`PlayerPalette`](#playerpalette) stores them.

#### PlayerRole::key

```rust
pub const fn key(self) -> &'static str
```

The role's key in `theme.json`.

#### PlayerRole::css_variable

```rust
pub const fn css_variable(self) -> &'static str
```

The Tailwind theme variable the web app reads the role from.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

### Spacing

```rust
pub enum Spacing {
    Compact,
    Comfortable,
    Roomy,
}
```

How much room the web app leaves around things.

The steps are small on purpose: every size in the app is a multiple of
one unit, so a bigger change would break layouts and touch targets.

**Variants**

- `Compact`: 6 percent tighter than classic.
- `Comfortable`: The classic spacing.
- `Roomy`: 6 percent looser than classic.

#### Spacing::ALL

```rust
pub const ALL: [Self; 3] = _
```

Every choice.

#### Spacing::key

```rust
pub const fn key(self) -> &'static str
```

The choice's name in `theme.json`.

#### Spacing::unit

```rust
pub const fn unit(self) -> u32
```

Tailwind's `--spacing` unit, in thousandths of a rem.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

## Functions

### classic_web_css

```rust
pub fn classic_web_css() -> String
```

The classic theme as the block built into the web app's own style sheet
(`ui/src/theme.generated.css`).

### json_schema

```rust
pub fn json_schema() -> Value
```

The JSON Schema of `theme.json`, for editors. It can't express the
contrast rules; `bookclerk-plugin check` applies them.

## Constants

### MAX_THEME_BYTES

```rust
pub const MAX_THEME_BYTES: usize = _;
```

Longest `theme.json`, in bytes.

### MAX_THEME_NAME_CHARS

```rust
pub const MAX_THEME_NAME_CHARS: usize = 64;
```

Longest theme name and logo description, in characters.

### SCHEMA_VERSION

```rust
pub const SCHEMA_VERSION: u64 = 1;
```

The theme format this crate reads and writes.

### MAX_FAMILIES

```rust
pub const MAX_FAMILIES: usize = 8;
```

Most families in one stack.

### MAX_FAMILY_LEN

```rust
pub const MAX_FAMILY_LEN: usize = 48;
```

Longest family name, in characters.

### MAX_LOGO_ASPECT

```rust
pub const MAX_LOGO_ASPECT: u32 = 6;
```

Most times wider than high a logo may be, so it fits a phone's top bar.

### MAX_LOGO_BYTES

```rust
pub const MAX_LOGO_BYTES: usize = _;
```

Largest logo file, in bytes.

### MAX_LOGO_SIDE

```rust
pub const MAX_LOGO_SIDE: u32 = 1024;
```

Largest logo width or height, in pixels.

### MIN_LOGO_HEIGHT

```rust
pub const MIN_LOGO_HEIGHT: u32 = 30;
```

Smallest logo height, in pixels: it is drawn about 30 high.

### SCRIM_OPACITY

```rust
pub const SCRIM_OPACITY: RangeInclusive<u8> = _;
```

Allowed scrim opacity, in percent: enough to set a dialog apart, never
hiding the page entirely.
