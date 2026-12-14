Meteor Books (Book Tracker)
===========================

A personal reading log built with Meteor between December 2015 and June 2016.
You add a book with its title, author, page count and the dates you started and
finished it, and the app works out how many days it took and your average pages
per day. Everything is stored in a single MongoDB collection called `books`.

What it looked like
-------------------

The screenshots below are **reconstructions**. No original screenshots were ever
committed, so each screen was rebuilt from the templates and stylesheets at that
point in the git history, using the same Bootstrap 3.3.6 the app used.

**June 2016, final version** (`82f6cb1`): grey page, black title bar, Home/Books
links, sign-in link and a fixed footer. The two `TEST` rows are the seed data the
server inserts on first run.

![Final version, June 2016](docs/screenshots/2016-06-final.png)

**Add/edit dialog** (the "Modal example" title really was left in the template):

![Edit dialog, June 2016](docs/screenshots/2016-06-edit-dialog.png)

**April 2016** (`c632e13`): Bootstrap styling, striped table, Edit/Delete buttons,
date picker and the days/average-pages calculation.

![Bootstrap version, April 2016](docs/screenshots/2016-04-bootstrap.png)

**January 2016** (`5189dbf`): the first real version, styled from Meteor's to-do
tutorial with a blue gradient background.

![First version, January 2016](docs/screenshots/2016-01-first-version.png)

What is certain and what is reconstructed:

- From the code: layout, headings and labels, table columns, colours, button
  styles, the `Do MMM YY` date format, the days and pages-per-day maths, and the
  `TEST` seed rows.
- Reconstructed: the book titles are sample data (no real reading list is stored
  in this repo). The "Sign in" link stands in for Meteor's accounts-ui widget, and
  the date fields are shown without the calendar popup the real app had.

How it's built
--------------

| Piece | Used for |
| --- | --- |
| Meteor 1.3.1 | Full-stack framework, MongoDB, live data sync |
| CoffeeScript | All app logic |
| Jade templates on Blaze/Spacebars | Page markup |
| Sass + Bootstrap 3.3.6 | Styling, modal (`peppelg:bootstrap-3-modal`), date picker (`rajit:bootstrap3-datepicker`) |
| Backbone router | Routes `/`, `/books`, `/account` (from meteor-backbone-boilerplate) |
| moment + twix | Date formatting and day counts |
| accounts-ui / accounts-password | Sign-in widget (books are not tied to a user) |

Layout:

- `client/` – page shell (`index.html`), router, header, books page logic,
  Jade templates and Sass.
- `server/` – the `books` collection, its allow/deny rules and seed data.
- `.meteor/` – package list and pinned versions.

Unused leftovers: a vendored copy of Mithril.js in `node_modules/`, `mrt:purecss`,
`iron:router` (its splash text is hidden in `shame.sass`), `less`, a placeholder
Google Analytics ID (`UA-XXXXX-X`), and `views/pages/home.coffee`, which uses the
long-removed `Meteor.render` API. The `.idea/` folder is IDE config that came back
when a clean-up PR was reverted.

History
-------

| Date | Change |
| --- | --- |
| Dec 2015 | Project created from Meteor's starter app |
| Jan 2016 | Book list with add/delete, Sass, Bootstrap, start/finish dates, moment.js |
| Feb 2016 | Add-book dialog |
| Mar 2016 | Edit books in the same dialog |
| Apr 2016 | Days and pages-per-day maths, Meteor upgrade, styled buttons, date picker; rewrite onto a Meteor + Backbone boilerplate |
| May 2016 | Moved to GitHub; `$set` fix so editing keeps all fields |
| Jun 2016 | Table no longer overflows its container (last change) |

Data stored in this repo
------------------------

No secrets, credentials, database dumps or real reading data are stored here,
in the current files or anywhere in the git history (no API keys, Mongo URLs,
`settings.json` or `.env` files). The only data is two placeholder books
inserted by `server/collections/books.coffee` when the collection is empty.
Meteor's local database lives in `.meteor/local`, which is git-ignored.

Known issues
------------

- `insecure` and `autopublish` are still enabled, and the server allows any
  client to insert or update any book. Fine for local use, not for hosting.
- The server defines allow/deny rules but none that allow `remove`, so the
  Delete button is most likely refused by the server since May 2016.
- The Home and Books nav links render with no space between them.

Running it
----------

To start the app, run `meteor` in a console.
To open the Mongo shell, run `meteor mongo` in a separate console while the app is running.
