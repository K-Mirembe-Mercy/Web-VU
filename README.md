# Victoria University Orientation and Student Support Hub

A mobile-friendly prototype hub for new Victoria University students. It brings registration, the timetable, fees and HESFS loans, the free AI training programme, and student guild contacts into one page, with a second page for a campus map and programme pages.

> **Prototype notice:** built for a web design coursework task. It is not an official Victoria University website. Confirm fees, dates and contacts at [vu.ac.ug](https://vu.ac.ug).

## Files

| File | Purpose |
|---|---|
| `index.html` | Entry point for GitHub Pages. Redirects to `orientation.html`. |
| `orientation.html` | The hub: five sections (Registration, Timetable, Fees and HESFS Loans, Free AI Training, Student Guild and Contacts) with jump links and Back to Top links. |
| `campus.html` | Three links (Free AI Training, Programmes, HESFS Loans) that open inside a named iframe, plus an embedded Google Map of the campus. |
| `orientation.css` | One external stylesheet for both pages. The box-model card rules are commented `Question 4b Box Model`. |
| `vu-logo.png`, `vu-logo-stacked.jpg` | University logos. |
| `campus-building.jpg` | Campus building photo. |
| `vc-lecture.jpg` | Vice Chancellor addressing students. |
| `ai-launch-poster.jpg`, `ai-training-poster.jpg` | Free AI training launch posters. |
| `guild-elections.jpg` | Student Guild election banner. |

All files sit in the repository root, so no folders are needed.

## Run locally

No build step or dependencies. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a GitHub account and sign in.
2. Click **New repository**, name it (for example `vu-orientation-hub`), set it to **Public**, and create it.
3. Click **uploading an existing file** and add all the files listed above.
4. Click **Commit changes**.
5. Open **Settings > Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose branch **main** and folder **/ (root)**, then click **Save**.
6. Wait one to two minutes, then refresh the Pages screen. Your live URL appears at the top:
   `https://<your-username>.github.io/<repo-name>/`

Take a screenshot at each step if your coursework asks for deployment evidence.

## After deploying: quick checks

- Open the live URL and confirm it lands on the hub.
- Tap each of the five jump links and each Back to Top link.
- On `campus.html`, click all three links and check the map loads.
- If a page stays blank in the iframe, that site does not allow embedding. Use the "open in a new tab" links under the iframe.

## Notes and known limits

- **Embedding:** `vu.ac.ug` and `education.go.ug` may block display inside an iframe. This depends on their server settings, not this code.
- **Content sources:** fee amounts, intake months, office hours and the 2026/2027 Guild President's name came from a search summary and should be verified before real use.
- **Privacy:** the page embeds Google Maps, which can receive visitors' IP addresses and device details. The iframes use `sandbox` and `referrerpolicy="no-referrer"` to limit this.

## Credits

University name, logos and photographs belong to Victoria University, Kampala, and are used here for assignment only.
