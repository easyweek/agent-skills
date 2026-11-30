---
name: add-easyweek-booking
description: Adds EasyWeek online booking to a website codebase. Use when the user wants a Book now button, booking buttons or a booking form from EasyWeek on their site.
license: MIT
---

# Add EasyWeek online booking to a website

EasyWeek shows the business's own booking form on its website through a small loader script. Reference of every option: https://support.easyweek.io/hc/en-us/articles/19318693889076

## 1. Ask before you edit

- **Booking link.** Ask for it, for example `https://booking.easyweek.io/their-company`. It is in the EasyWeek account under Integrations and Apps › Booking Widget (https://my.easyweek.io/apps/widget). Never invent a company name. Use the host of that link (most companies have `booking.easyweek.io`).
- **Where booking should show**, if the user did not say:
  1. a floating "Book now" button on every page (default),
  2. their own button or menu link,
  3. the form inside one page,
  4. a separate full booking page.

## 2. Find the shared layout

| Stack | Where the floating button goes |
| --- | --- |
| Plain HTML | Every page, right before `</body>`, or the shared footer include |
| Next.js App Router | `app/layout.tsx` through the React component below |
| Next.js Pages Router | `pages/_app.tsx` through the React component below |
| React with Vite or CRA | The root component through the React component below |
| Vue, Nuxt | The root layout: load the script once, create the widget in `onMounted`, `destroy(true)` in `onBeforeUnmount` |
| Astro, SvelteKit, Remix | The root layout, right before `</body>` |
| WordPress theme | `footer.php`, right before `</body>`, or the plugin https://github.com/easyweek/wordpress-booking-plugin |
| Shopify theme | `layout/theme.liquid`, right before `</body>` |
| Laravel, Django, Rails | The base template (`layouts/app.blade.php`, `base.html`, `application.html.erb`), right before `</body>` |

Load the script once per page. If the project already has `widget.js` from EasyWeek, change that code instead of adding a second copy.

## 3. Insert the code

Floating button:

```html
<script src="https://booking.easyweek.io/widget.js"></script>
<script>
  var ewWidget = new EasyWeekWidget({
    url: 'https://booking.easyweek.io/their-company',
    button: { text: 'Book now', showText: true }
  })
</script>
```

Own button or link instead of the floating one: leave out `button`, add `trigger: '.book-now'` and give the user's element the class `book-now`. Never use the class `EWBookingWidgetTrigger` for the user's elements: it is the class of the floating button itself, and an element with it is pinned to the corner of the screen.

Form inside a page:

```html
<script src="https://booking.easyweek.io/widget.js"></script>
<iframe src="https://booking.easyweek.io/their-company" style="border: 0; max-width: 100%;" frameborder="0" referrerpolicy="origin" width="550" height="600"></iframe>
```

Full booking page: the same iframe with `style="border: 0; display: block; width: 100%; height: 100vh; height: -webkit-fill-available; height: 100dvh;"` and no width or height.

React and Next.js: copy https://raw.githubusercontent.com/easyweek/booking-widget-react/main/components/easyweek.tsx into the project unchanged, wrap the root layout once in `<EasyWeekProvider url="…" button={{ text: 'Book now', showText: true }}>`, use `useEasyWeek().open()` or `.openService(serviceId, locationId)` for own buttons and `<EasyWeekEmbed url="…" title="…" />` for the form inside a page. Do not add the script tag by hand there.

## 4. Rules

- Keep the loader script next to an iframe and keep `referrerpolicy="origin"`: the loader handles the payment page and the thank-you page.
- Always load `widget.js` from the EasyWeek host; never copy or proxy it.
- Brand colours: `button.background`, `button.color`, `button.textColor`, `button.textBackground` for the floating button; `colors` with all five `#rrggbb` values (`primary`, `onPrimary`, `surface`, `onSurface`, `background`) for the form.
- A service, a location or a specialist straight away: deeper links such as `https://booking.easyweek.io/their-company/{locationId}/{serviceId}`, or the methods `setProduct`, `setBranch`, `setUser`.
- On a site builder without file access, tell the user where the builder keeps custom code: https://github.com/easyweek/widget-example-integration#website-builders

## 5. Check

- Run the project's build or type check.
- Open a page: exactly one floating button on desktop and phone widths, a click opens the booking form, the console has no errors from `widget.js`.
- Nothing else on the page moved.

Tell the user what you changed, in which file, and how to change the button text or colours later.
