# L.I.V.E. — Project Website

Website for **L.I.V.E. (Lung Internal Visualization Engine)**, a Florida Tech senior design project: an autonomous robotic stethoscope that records lung sounds at set points across the back, compares them against a reference database, and maps the results into a color-coded lung visualization for physicians.

The website covers:

- the problem L.I.V.E. addresses and why it matters
- the project's goals and approach
- the system's main features
- current status, with links to each milestone's reports and presentations
- the team, faculty advisor and sponsor
- demos and media
- contact information

## Running locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Structure

```
index.html            # All page content: title screen + main site sections
css/style.css         # Pixel theme, layout, responsive nav, icons
js/main.js            # Title-screen transition, replay intro, mobile menu
images/
  assets/             # Title-screen background art
  icons/              # SVG icons (applied through CSS classes like .icon-lungs)
  profiles/           # Original team/advisor photos
  profiles/optimized/ # Resized photos actually used on the page
```

## Updating content

As the project progresses, the site is updated with:

- new milestones and their dates
- reports (plans, requirements, design and test documents, progress evaluations)
- presentations
- demos, such as videos and lung sound recordings

## Team

| Name | Role |
| --- | --- |
| Ethan Van Brunt | Team Lead |
| Jacob Carton | Data Lead |
| Santiago Raigoza | Software Lead |
| Connor Shanley | Hardware Lead |

Faculty advisor and client: **Dr. Silaghi**, Department of Electrical Engineering and Computer Science, Florida Institute of Technology.
