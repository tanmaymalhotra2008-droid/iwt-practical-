# IWT Practical Portfolio | 26CSE0106

**Chitkara University** · B.E. CSE (AI & Future Technologies) · Semester 1 · July–December 2026.

This repository contains eight individual practicals based on the Lab Plan on pages 4–5 of the supplied Introduction to Web Technologies course handout. The root `index.html` is the practical directory. Every practical has its own folder and its own `index.html`.

## Practical files

| Practical | Folder | Course outcome |
|---|---|---|
| 1. Client–Server Architecture and HTTP observation | `practical-01-client-server/index.html` | CO1 |
| 2. Semantic HTML blog | `practical-02-blog/index.html` | CO2 |
| 3. Contact form, product table, favicon and SEO | `practical-03-forms/index.html` | CO2 |
| 4. CSS types, selectors and specificity | `practical-04-specificity/index.html` (+ `style.css`) | CO3 |
| 5. CSS formatting, box model and units | `practical-05-box-model/index.html` | CO3 |
| 6. Flexbox navigation and responsive design | `practical-06-responsive/index.html` | CO3 |
| 7. Pseudo-classes, pseudo-elements and animation | `practical-07-effects/index.html` | CO4 |
| 8. Bootstrap grid, utilities and deployment | `practical-08-bootstrap/index.html` | CO5, CO6 |

## Run locally

Clone the repository and open the root `index.html` in a browser. Choose any practical from the directory. No build step is required. The Bootstrap practical loads Bootstrap from jsDelivr and requires an internet connection.

## Important demonstration notes

- For Practical 1, open Browser Developer Tools → Network, reload a page and record the actual request URL, method, status, headers and timing. These values vary by browser and network, so the observation fields are intentionally completed by the student.
- Practical 3 demonstrates client-side form controls and browser validation. It has no backend, so submissions are not stored or emailed.
- Practical 4 includes a separate external `style.css` file and internal and inline CSS examples.
- Use the examples to practise explaining the code and observed output during your lab evaluation.

## GitHub Pages deployment

A GitHub Actions workflow is included at `.github/workflows/pages.yml`. In the repository, open **Settings → Pages** and choose **GitHub Actions** as the source if it is not already selected. Then open **Actions** and confirm that the deployment workflow completes successfully.

Expected URL: https://tanmaymalhotra2008-droid.github.io/iwt-practical-/
