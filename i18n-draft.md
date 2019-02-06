i18n spec
=========

This is temporary place to stabilize API, until moved to repo 

User API
--------

Based on `gettext` principles, but focused on simplicity.

Usage example:

```C
#include "i18n_embedded.h" // library
#include "translations.h"  // generated translations

i18n_init(i18n_translations);    // load translations
i18n_set_locale('en-GB', true);  // set default (fallback) locale
i18n_set_locale('ru-RU');        // set active locale

// In other file:

#define _(x) i18n_gettext(x)

char* mytext = _("my text to translate");
char* my_plural_text = _(number, "my text to translate");
```

### bool i18n_init(i18n_translations_struct translations)

Attach generated translations to be used by `i18n_gettext()`.


### bool i18n_set_locale(char* name [, boolean is_default])

Set locale to be used by `i18n_gettext()`.

- _name_ - locale name, case insensitive (`en-GB`, `ru-RU`). If empty string passed - switch to default locale.
  - Should be case insensitive and allow `_` instead of `-`.
  - Locale names are not restricted to standard list, but only ascii chars allowed (for simple normalization).
- _is_default_ - optional, mark locale as default for fallback. If never set - use first one from compiled catalog.

Returns `false` if locale not found (use default one then).


### char* i18n_gettext(...)

Mapped to `_(...)` or `t(...)` via `#define`

- `char* _(char* 'text')` - get translated text
  - if not translated, return fallback (try basic locale first, then function param if basic not exists)
- `char* _(NumberType number, char* 'text')` - get plural for of translated text
  - function variants should support all useable C number types - bytes, int, long, float, double
  - the same fallback if plural form missed
    - don't forget to switch plural selector when fallback used 

Later, if extend with `sprintf`-like formatter (not sure):

- `char* _('text with param %s', optional1, optional2, ...)`
- `char* _(number, 'text with param %s', optional1, optional2, ...)` (for plurals)

### _n() - "not translate guard"

**TBD**

Some texts should not be translated (icons, for example). Need to avoid false extractor triggering and garbage in configs/imports.

Why `gettext` suggest to use `_n()` for such things, instead of removing `_()` wrapper at all? Need to understand use cases. Should we have this feature?


**TBD**

Ideally, it would be nice to have `_(text, plural_number)` for plurals. But this will close possibility to extend function with optional params. Can this be resolved?


Utilities (scripts)
-------------------

Written in `node.js`.

### i18n_xtract

Scan directories/files end extract phrases to config.

- Multiple sources/targets support needed (may be convenient for modules)
- If target exists - merge content
- Report if phrase exists in config, but missed in source (after rename, for example)

Initial extractor can be regexp-based. That's dirty, but should be enougth.


### i18n_merge

- report lost translations (no params), may happen after untranslated text (msg_id) update
  - in theory, we can add advanced recommendations later, based on levenshtein distance check
- merge phrases by `msg_id`.


### i18n_compile

Generate catalog file for `#include` from config.

- (?) can be extendable for other formats/languages (Rust, for example)


### i18n_lint

**TBD**

Consistency checker. Good got CI.

- May check floating phrases (with missed msg_id)
- Wrong number of plurals for specific language
- Anything else?

Did not decided, if this should be a separate tool, or part of extractor.


### font builder

- Wich font formats should be supported, except ttf?
  - I would prefer ONLY web fonts (ttf/woff/woff2), but can we support low resolution pixel fonts this way?
- Should allow define any combination of ranges ans single glyphs
- Should allow load options from file - can be massive.

**TBD**

By default, it may build glyphs set automatically, from used phrases + some options for defaults

- is autodetect useable at all?
  - may be not for languages with short alphabets, and yes for "hieroglyph-ic" languages (Chinese and others).
- who is responsible to generate list of char codes? That's not fontbuilder task
  - probably, option of extractor
- do we need to merge multiple src fonts (text + icons, for example)?
- do we need to remap glyph codes? (may be for icons, + avoid merge conflicts)

LVGL requirements
-----------------

**TBD**

Which functions needed in lvgl to use i18n?


## Unresolved

- Clarify global function names (prefixes?) to avoid possible conflicts with other libs
- Clarify script names to avoid collisions with outher programs
- Should scripts to be in the same repo or in separate one?
  - IMHO, same on start, for simplicity, may split later (may be never :)
- Where to place font builder?
  - That's formal, but what is licence for pixel fonts, generated from other ones?
  - Probably, worth keep those (TTF) separate, to not affect MIT sources.
- Plurals call - can we place text first, and keep extendability with optional params?
  - We could use separate name like `_p(text, number, optionals...)`, with mandatory second param, but this looks ugly.