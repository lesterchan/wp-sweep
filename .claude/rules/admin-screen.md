---
paths:
  - "includes/class-wp-sweep-admin.php"
  - "includes/class-wp-sweep-list-table.php"
  - "js/**"
  - "tests/js/**"
  - "tests/e2e/**"
---

# The Tools screen

## `includes/class-wp-sweep-admin.php` and `class-wp-sweep-list-table.php`

One screen, `add_management_page()` at `tools.php?page=wp-sweep`, where the
plugin sat for its whole released life. Sweeping is maintenance against the
installation, which is what Tools is for. **This only works because there is no
settings screen** — Tools has no submenus, so a second screen would have to
become a tab of this one, putting a data screen and a settings form on the same
page. That was tried and reverted; do not propose it again without reading why.

The rows come from `WP_Sweep_List_Table`: pagination at 20, sortable columns,
group views, a bulk sweep and a `no_items()` message. Every sweep carries a
`description` in `get_sweeps()`, rendered under its name.

**Sweep and Details are a column, not row actions.** WordPress hides row actions
until hover, which is right when the row is the subject and the actions are
secondary. Here the action is the whole point, and hover reaches nothing on a
touch screen. Do not move them back.

**Every row has a checkbox, including a row with nothing to sweep.** Withholding
it left gaps down the column and made the header select-all claim rows it did
not select, and it never prevented a no-op anyway — the count is a snapshot from
when the page rendered.

**The bulk form carries exactly one nonce.** `WP_List_Table::display_tablenav()`
prints `wp_nonce_field()` for `bulk-sweeps` itself, in a field named `_wpnonce`.
Printing a second `_wpnonce` beside it does not add a check, it replaces one —
PHP keeps the last field of a repeated name — and every bulk sweep failed with
"The link you followed has expired". Verify `bulk_nonce_action()`, never a
nonce of the screen's own.

**Every path works without JavaScript.** The buttons are real nonced links and
the bulk action is a real form post, both handled in `handle_request()`. The
script intercepts them so the screen updates in place. Do not add a control that
only works with the script running.

**The default view renders no counts.** Computing every count before printing a
byte is what timed the screen out on large databases, so the rows render with
pending cells and the script fetches the numbers afterwards — totals first,
then one row at a time, deliberately sequential so a big database never gets
nineteen concurrent scans. The three renders that do compute counts with the
page: `counts=now` (the `<noscript>` link — this is the no-JavaScript path, so
the row actions and the bulk form must carry the parameter through their
reloads), a sort on the Count column (rows cannot be ordered by numbers the
render does not have), and a site returning false from `wp_sweep_defer_counts`.
A pending cell carries the same action/name/type/nonce vocabulary as the row
actions; a row whose count is deferred (null) keeps its buttons, and the script
swaps them for the dash when a zero arrives. The count nonce actions are
`wp_sweep_count_<name>` and `wp_sweep_totals` — more names a sweep must never
take.

**A finished sweep reports into one region, found by id and nothing else.**
It is printed **immediately after the `<hr class="wp-header-end">` that follows
the `<h1>`, where `settings_errors()` has just printed the reload path's
message**, and the script builds `notice notice-success` rather than the pre-4.1
`updated`. A bulk sweep posts and reloads; a row's Sweep button does not. If the
two are not in the same place and the same classes, one screen answers the same
question two different ways — which it did, with this region sitting below the
warning, the description and the totals table. Moving it means moving it in
`tests/js/helpers.js` too.

**Where the reload path's message lands is core's decision, not this file's.**
`wp-admin/js/common.js` collects every `.notice` on the screen and re-inserts
the lot of them directly after `hr.wp-header-end`, and after the first heading
it can find when a screen prints no marker. So two lines of markup are what keep
the two paths together, and neither is decoration:

* the `<hr class="wp-header-end">` between the `<h1>` and the region — it is
  what `settings_errors()`' notice is moved to, so the region has to be the next
  thing after it;
* `inline` on the permanent backup warning — core's opt-out from that
  gathering. Without it the warning is hoisted to the marker too, lands between
  the reload path's message and the region, and the two paths report on opposite
  sides of it. That is what the screen did after the region was first moved up
  under the heading: measurably closer together, still not in the same place.

Nothing may be printed between `settings_errors()` and the region, and nothing
above the marker. `WP_Sweep_Admin_Test::test_both_report_paths_land_together()`
asserts the markup and `tests/e2e/admin.spec.js` measures the DOM the browser is
actually left holding — which is the only place the question can be settled,
since jsdom runs none of core's scripts. The order the fixture transcribes is
both what PHP prints and what the browser ends up with, and it is only both
because of those two lines.

`WP_Sweep_Admin::MESSAGE_ID` is printed once, on a `role="status"` div above the
form, and every Sweep row action carries the same id in `aria-controls`; the
script resolves the region through that attribute. It used to find it by walking
back through `.table-sweep`'s previous siblings, which cannot work on this
screen — the table is inside the `<form>` and the region is outside it, so the
walk ran out of siblings inside the form, `showMessage()` returned early, and
**no sweep reported its result at all.** That was true for the whole of the
2.0.0 rewrite and only Playwright caught it. Do not print a second region, and
do not replace the attribute with a walk: the distance between the two elements
is a thing the markup is free to change, and the id is not.

**Details entries are database values.** The script writes them with
`textContent` and the no-JavaScript path escapes them. Comment author names are
supplied by whoever left the comment; building that list with string
concatenation is how the stored XSS fixed in 2.0.0 got there.

`settings_errors()` prints its message unescaped, so anything handed to
`add_settings_error()` is escaped first — sweep results come back through the
public `wp_sweep_sweep` filter.
