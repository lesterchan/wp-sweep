# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

**Run the PHP test suite (Docker is the only prerequisite):**
```bash
bin/test.sh                     # starts wp-env, installs deps in the container, runs PHPUnit
bin/test.sh --filter WP_Sweep_Sweep_Test
bin/test-multisite.sh           # the same suite as a network
```

**Measure coverage** (needs Xdebug, so the environment has to be restarted):
```bash
npx @wordpress/env start --xdebug=coverage
bin/test.sh --coverage-filter includes --coverage-text
npx @wordpress/env start          # back to normal, Xdebug is slow
```

**Run the script tests and linters:**
```bash
npm install
npm run test:js                 # vitest + jsdom
npm run lint:js                 # eslint
npm run lint:js:fix
```

**Lint PHP against WordPress Coding Standards:**
```bash
$(composer global config bin-dir --absolute)/phpcs -q .
$(composer global config bin-dir --absolute)/phpcbf -q .
```

`phpcs.xml` is shared wording rather than a per-plugin ruleset. Do not add a
local rule to it and do not add a `phpcs:ignore`: there are currently zero
inline suppressions in this plugin, and a sniff firing in `includes/` is a bug
in the code rather than a rule to silence.

**Static analysis.** `composer analyse` runs PHPStan at level 8 over the main
file, `uninstall.php` and `includes/`, and CI fails on anything it reports.
`phpstan-baseline.neon` holds the errors that already existed when the analysis
was switched on — a new one fails the build, and a fixed one leaves a stale
entry that PHPStan names and that gets deleted rather than regenerated around.
Regenerating the whole baseline to make a run green is the one thing the file
exists to prevent. `phpstan-stubs/constants.stub` declares only the constants
the main file computes with a function call, which PHPStan will not call to
find out; never a literal it already defines, because that is a second copy of
the version string.

**WP-CLI (requires a running WordPress install):**
```bash
wp sweep --all
wp sweep revisions auto_drafts
```

**REST API (requires the `activate_plugins` capability):**
```
GET    /wp-json/sweep/v1/count/<name>
GET    /wp-json/sweep/v1/details/<name>
DELETE /wp-json/sweep/v1/sweep/<name>
```

wp-env runs on ports 8924 (dev) and 8925 (tests).

## Architecture

### Entry point

`wp-sweep.php` carries the header, the GPL block, the six constants
(`WP_SWEEP_VERSION`, `WP_SWEEP_DB_VERSION`, `WP_SWEEP_SLUG`,
`WP_SWEEP_MAIN_FILE`, `WP_SWEEP_DIR`, `WP_SWEEP_URL`), one `require_once` and
one call. No logic.

**Never build a path or URL from the literal string `wp-sweep`.** Use
`WP_SWEEP_DIR` and `WP_SWEEP_URL`, which are derived from `__FILE__`. The plugin
has to keep working when it is installed under a different directory name, and a
hardcoded slug fails silently — the script 404s while the markup still looks
well-formed. `WP_Sweep_Admin_Test` asserts on this. `WP_SWEEP_SLUG` is the
literal slug on purpose, and nothing in `includes/` reads it any more — it is
declared for consistency with the other constants rather than because anything
needs it. Do not reach for it to save typing a literal: its last caller was
`add_command()`, and see below for why that stopped.

**The WP-CLI command and the REST namespace are bare nouns, not the slug**:
`wp sweep` and `sweep/v1`, which is what the released 1.2.0 shipped. A `wp-`
prefix is a wordpress.org directory convention rather than a naming rule for
what a plugin registers — `wp wp-sweep` stutters, and the ecosystem norm is the
brand (`wp wc`, `wp yoast`, `wp jetpack`). A bare noun is claimable by another
plugin, and that is the accepted trade. **Do not pass `WP_SWEEP_SLUG` to
`add_command()`**; `WP_Sweep_CLI_Test` fails if you do.

`sweep` is a specific enough noun to claim. Names like `email`, `print` and
`stats` are not, and a plugin registering one of those should qualify it.

### `includes/class-wp-sweep.php` — the engine

`WP_Sweep` is a singleton reached through `WP_Sweep::get_instance()`.

* `get_sweeps()` — the single canonical list: name => label, type, group. The
  REST API, the WP-CLI command, the AJAX handlers and the screen all defer to
  it. **Do not add a second copy.** The declaration order is the order the
  sweeps must run in: posts are deleted before the sweeps that hunt for the meta
  that deleting them just orphaned.
* `count()`, `details()`, `sweep()` — three parallel switches keyed on a sweep
  name. `WP_Sweep_Sweep_Names_Test` fails until all three handle a new name.
* `total_count()` — rows in a table, for the "% of" column.
* `db()` — **every database call in the plugin goes through here.** It is the
  one place that documents why a plugin hunting rows no WordPress API can see
  cannot cache them. Callers build the literal SQL and call `$wpdb->prepare()`
  themselves, so the sniffs still see a literal.

Where a list length varies, use the idiom WPCS recognises rather than
interpolating a pre-built clause:

```php
$wpdb->prepare(
	"SELECT ... WHERE x IN (" . implode( ', ', array_fill( 0, count( $ids ), '%d' ) ) . ')',
	$ids
);
```

Meta key exclusions are matched **in PHP**, not with SQL `LIKE`, because `LIKE`
treats an underscore as a single-character wildcard and meta keys are full of
underscores. An empty exclusion list must never reach `NOT IN ()`, which is a
syntax error rather than a match-nothing clause.

### What WP-Sweep stores: nothing

No settings row, no version row, no tables, no capabilities, no scheduled
events. It has no settings and nothing to migrate, so it writes nothing at all —
there is no options class and no upgrade routine. `WP_Sweep_Options_Test` boots
the plugin and fails if any `wp_sweep_*` row appears.

The one tunable is the `wp_sweep_limit_details` filter, defaulting to
`WP_Sweep::DEFAULT_LIMIT_DETAILS` (500). It was briefly the single field of a
settings screen; one field does not earn a screen, an option row, a
`register_setting()` and a sanitiser.

`uninstall.php` still deletes `wp_sweep_options` and `wp_sweep_version`. Nothing
writes them now and no released version ever did, so that is purely for installs
that ran a 2.0.0 beta.

`wp_sweep_transient_options` and `wp_sweep_details_transient_options` are
**nonce actions** for the sweep named `transient_options`, built as
`'wp_sweep_' . $name`. They are neither options nor transients. No sweep is
named `options` or `version`, and `WP_Sweep_Regressions_Test` keeps it that way.

### Capabilities

The sweep surface takes `activate_plugins` (`update_plugins` returns false when
`DISALLOW_FILE_MODS` is set, which took the screen away from the administrators
who needed it). It resolves through one filter, `wp_sweep_capability`, with a
context: `sweep`, `ajax` or `rest`.

**Under multisite that capability is not what it looks like.** Core's
`map_meta_cap()` adds `manage_network_plugins` to `activate_plugins` unless the
network admin has delegated the Plugins menu, which is not delegated by default,
so an ordinary site administrator cannot sweep. That is correct for something
that deletes data. Tests go through `WP_Sweep_Creates_Admins::create_admin()`,
which grants super admin when `is_multisite()`; do not weaken the gate to make a
test pass.

### Hooks

Nineteen, all prefixed `wp_sweep_`, all carrying a `@since`. Sixteen shipped
before 2.0.0 and are public API — **do not rename them.**
`WP_Sweep_Filters_Test` pins the exact set.

### Adding a new sweep

1. Add an entry to `WP_Sweep::get_sweeps()`, in the position it must run in,
   **with a `description`** saying what it removes. These rows delete data that
   does not come back, and a label like "Orphaned Term Relationships" tells a
   site owner nothing about whether it is safe to tick.
2. Add a `case` for it in `count()`, `details()` and `sweep()`.
3. Add its table type to `get_sweep_types()` and `total_count()` if it is new.
4. `WP_Sweep_Sweep_Names_Test` fails until all three switches handle it, and
   `test_every_sweep_carries_a_description` until it has one. The screen needs
   no edit — the rows are generated.

## More detail

Each file below loads by itself when Claude Code opens a file it covers. Anyone else
should read the matching one before changing that part.

| Working on | Read |
|---|---|
| Tests | `.claude/rules/testing.md` |
| The Tools screen, its script and its list table | `.claude/rules/admin-screen.md` |
