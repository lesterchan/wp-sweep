---
paths:
  - "tests/**"
  - "bin/test*.sh"
  - "phpunit*.xml.dist"
---

# Testing

## Testing

`tests/` holds the PHPUnit suite against a real MySQL database via wp-env, plus
vitest/jsdom tests for the script. Test files are `test-*.php` — **discovery is
by that prefix, so a misnamed file is silently not run.** Every other file in
`tests/` is `helper-*.php`. Classes are `WP_Sweep_<Area>_Test` extending
`WP_Sweep_TestCase` in `helper-testcase.php`.

Notes that will save time:

- Tests reach the plugin through the `sweep()` accessor on `WP_Sweep_TestCase`
  rather than naming the class, so a rename is one line.
- Counts are asserted as deltas against a baseline captured per test, because
  the database is shared and may already hold a stray orphan row.
- `source_without_comments()` strips comments before any assertion about the
  source. A docblock explaining why something was removed otherwise reads as the
  thing itself.
- `$wp_scripts` survives the transaction rollback between tests and has to be
  reset, or a handle enqueued by one test is still enqueued in the next. So does
  `$wp_settings_errors`; `render_admin_page()` clears it.
- A `WP_List_Table` reaches `WP_Screen::get()`, so a test touching one has to
  call `set_current_screen()` first.
- The AJAX tests go through `_handleAjax()`, not the handler directly: the test
  case's die handler is what closes the buffer `_handleAjax()` opened. Catch
  `WPDieException`, the parent — `wp_die()` only throws the `WPAjaxDie*`
  subclasses while `wp_doing_ajax()` is true, and the plain parent escapes a
  catch list naming only the subclasses.
- **`_handleAjax()` fires `admin_init`, and core hangs its update checks off
  that hook.** They call api.wordpress.org, which the container cannot reach,
  and `convertWarningsToExceptions` turns core's complaint into a test error.
  `WP_Sweep_Ajax_Test::set_up()` removes `_maybe_update_core`,
  `_maybe_update_plugins` and `_maybe_update_themes` for this reason. Without it
  the suite fails perhaps one run in four, always in a different AJAX test,
  never the same one twice.
- **Run the suite in random order when chasing an intermittent failure.** It is
  what turned that one into a reproducible bug:
  `bin/test.sh --order-by=random --random-order-seed=5714`. PHPUnit prints the
  seed on every run, so a failure can be replayed exactly.
- `phpunit.xml.dist` turns on `beStrictAboutTestsThatDoNotTestAnything`,
  `failOnWarning` and `failOnRisky`. A test without an assertion is fatal.
- **`tests/js/helpers.js` is a transcription of what the screen renders, not a
  convenient DOM.** `sweepSection()` must stay the shape `render_page()` and
  `WP_List_Table::display()` actually produce, down to the form, the tablenav
  and the table's own select-all checkboxes — an unscoped
  `querySelector( 'input[type="checkbox"]' )` finds the header's, not the row's.
  The fixture that hid the message-container bug was a plausible two-element DOM
  the plugin has never emitted: the tests agreed with the script, the script
  agreed with the tests, and neither agreed with the screen.
  `tests/js/fixture.test.js` now pins the fixture to the PHP that produces it —
  the id, the `aria-controls`, the region outside the form and the table inside
  — and `WP_Sweep_Admin_Test::test_the_sweep_message_region_is_outside_the_form()`
  asserts the same shape against real rendered output. Change the screen's
  markup and those two are what tell you the fixture has gone stale.
- Playground is not used here. It is SQLite, and this plugin is almost entirely
  `SHOW TABLES`, `OPTIMIZE TABLE`, `GROUP_CONCAT`, `HAVING` and correlated
  `NOT IN` subqueries.

## Assertion messages

Every assertion in the suite carries a failure message — not only the ones
PHPUnit would report opaquely. The backlog that once existed here is cleared;
keep new tests at the same standard.
