# Dot Bookstore: Website Overhaul Proposal
Author: Shahd Mohamed · Group 3 · 31 December 2026

## 1. Today’s site
The old site is a set of hand-edited pages. The book list is out of date, it is slow on phones, and customers cannot order or ask to be notified.

Three problems from my audit of my live page:
- The page has no meta description, so search results may show poor summaries to people looking for the store.
- `robots.txt` is reported as not valid, so search engines get no clear crawling rules.
- `favicon.ico` returns 404, which logs a console error and leaves the browser tab without the store’s icon.

## 2. Lighthouse audit
![Lighthouse scores](images/lighthouse-before.png)

| Category | Score | Top finding (element or file) | Fix |
|---|---|---|---|
| Performance | 100 | `style.css` blocks rendering (minor) | Keep CSS small; inline critical styles if it grows |
| Accessibility | 100 | No failed automated checks | Keep it: add alt text and labels to new content |
| Best Practices | 96 | Console error: `/favicon.ico` returns 404 | Add an icon and link it in `<head>` |
| SEO | 82 | No meta description in `index.html`; `robots.txt` not valid | Add a meta description; serve a valid `robots.txt` at the domain root |

## 3. Goals
- Lighthouse Performance 90+ on Mobile, with Largest Contentful Paint under 2.5 s.
- Lighthouse Accessibility 95+ and SEO 95+ on Mobile, with alt text on every book cover.
- A customer can find a book by title in under 10 seconds on a phone.

## 4. Proposed site
- **About page (static):** its content rarely changes.
- **Searchable catalogue (full-stack):** book data and availability live in a database.
- **Notify me form (full-stack):** an API validates and saves each request.

## 5. Tools
- HTML, CSS and JavaScript for the front end, hosted on GitHub Pages.
- Node.js with Express for the API, on a separate host, since GitHub Pages serves only static files.
- PostgreSQL for books and notification requests.

## 6. Plan
1. **Fix the basics:** fast, accessible static pages over HTTPS, with a meta description.
2. **Catalogue:** database, API and search.
3. **Notify me:** the form, its API endpoint and storage.

## 7. How we work
Each task gets its own branch from an up-to-date `main`. Every change goes through a pull request, needs one teammate’s review, and is merged by the author after approval.

## 8. Risks
- **Outdated book data:** give the owner one place to update stock, and check it weekly.
- **Customer emails leaking:** collect only what is needed, use HTTPS and keep passwords and keys out of the repo.

## Part A answers
**1. Static or full-stack?** A static site sends the same ready-made files to every visitor, while a full-stack app has a front end, an API and a database. The About page fits a static site because it rarely changes. The catalogue should be full-stack so stock can be updated in one place and searched. The Notify me form also needs an API and a database, because GitHub Pages cannot store what customers submit.

**2. Top three problems.** First, the 2.4 MB hero photo pushes Largest Contentful Paint to 7.8 s and hurts phone users, so I would resize and compress it and serve it as WebP. Second, loading over http:// exposes every visitor to interception or tampering, so I would enforce HTTPS. Third, light grey text and missing alt text hurt people with low vision or screen readers, so I would darken the text and describe each cover.

**3. Plan.** The team would first fix speed, accessibility and HTTPS, because these hurt visitors today and need no back end. Second comes the searchable catalogue, the main reason customers visit. Third is the Notify me form, which depends on the book data from phase two. Developers work on separate branches, open pull requests, get a review and merge into `main`, pulling often so conflicts are caught early and no work is lost.
