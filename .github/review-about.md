An add-on bundle for EasyAdmin 5 in Symfony, published on Packagist as `runio/easyadmin-ux`. It adds layouts that each user can choose, a command palette, faster navigation, and tables with saved views and per-user columns.

What matters most:

- Each user's choices are saved per user. One user must never read or change another user's preferences.
- Every request that saves something checks the CSRF token and the logged-in user, through the controllers in `src/Controller/`.
- A return address after saving stays inside the site (`src/Http/SafeReturnPath.php`): no open redirect.
- The admin keeps working when the preferences table does not exist yet.
- Output goes through Twig escaping. JavaScript in `public/` must not put user text into the page as HTML.
- It is a library: a change of a public class, option, route or template block can break the applications that use it.

`demo/` is a Symfony application for trying the bundle and for the browser tests in `e2e/`. It is not shipped.
