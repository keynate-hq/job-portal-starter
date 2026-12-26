# job-portal-starter

A dependency-free, accessible job board starter in a single `index.html`: keyword search, location and job-type filters, a job detail view, and saved jobs stored in `localStorage`. This is a new open-source project with no claimed users, employers, or adoption.

## Quick start

```bash
git clone https://github.com/keynate-hq/job-portal-starter.git
cd job-portal-starter
python3 -m http.server 8000
```

Open http://localhost:8000, or open `index.html` directly. No build step, no dependencies.

## Features

- Semantic HTML, labelled controls, and keyboard-friendly interaction.
- Sample listings with company, location, type, salary range, and tags.
- Combined search + filters with a live result count.
- Save jobs with one click; saved state persists in the browser.
- Detail view with description, responsibilities, and an apply link placeholder.

## Customizing

Edit the board name in `index.html`, colors in the `:root` CSS variables, and the `JOBS` array in the script. For real listings, fetch JSON from your API or ATS with the same fields: `id`, `title`, `company`, `location`, `type`, `salary`, `tags`, `description`, and `applyUrl`. Replace the sample apply links with your real application flow — never collect resumes in a static page without a secure backend.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Disclosure

Maintained by Kanhaiya Kumar, founder of Keynate (https://keynate.com). The starter itself is fully open source.

## License

[MIT](LICENSE)
