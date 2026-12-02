# Hailey Miser · Portfolio

My portfolio website. The front page is a photo of my desk with my name across it; the folders on the desk open into a full-screen set of file dividers.

Everything lives in one file, `index.html`. Photos go in the `images/` folder and the display fonts in `fonts/`.

## See it live

https://haileymiser.github.io

Every change saved to `main` goes live in about a minute.

## How it works

- **Front page.** The desk photo fills the screen (`images/desk-landscape.jpg` on wide screens, `images/desk-portrait.jpg` on phones). Scrolling moves only the name; the desk stays still. Once the name is gone, a note points to the folders.
- **Opening the files.** Clicking the folders zooms them to full screen, the cover swings open, and eight dividers fan out. Click a divider (or its tab) to open it.
- **Flipping through.** Use the tabs, the Prev / Next buttons, the arrow keys, or a sideways swipe. Escape goes back to all files, then back to the desk.
- **Links to a file.** `#files` opens straight to the dividers; `#cases`, `#design`, `#seminole`, `#ama`, `#experience`, `#about` and `#contact` open that file.

To use a different desk photo, replace the two files in `images/` with the same names. If the folders sit somewhere else in the new photo, update their position in `index.html`: search for `const SCENES`.

## Edit text

1. Open `index.html` on GitHub and click the pencil icon (or press `.` to open the web editor).
2. Search (Ctrl/Cmd + F) for the words you want to change and type over them.
3. Click **Commit changes**.

Each file starts with a comment, so you can jump straight to it:

| File | Search for |
|---|---|
| Introduction | `<!-- 00 INDEX -->` |
| Case studies | `<!-- 01 CASES -->` |
| Media & design | `<!-- 02 DESIGN -->` |
| Seminole Solutions | `<!-- 03 SEMINOLE -->` |
| AMA spotlight | `<!-- 04 AMA -->` |
| Experience (Internships) | `<!-- 05 EXPERIENCE -->` |
| About | `<!-- 06 ABOUT -->` |
| Contact | `<!-- 07 CONTACT -->` |

## Add a photo

Every photo frame already looks for a file in `images/`. Upload a JPG with the matching name (Add file → Upload files) and it appears; until then the frame shows its label. Photos are cropped to fit, so any size works.

| File name | Where it shows | Shape |
|---|---|---|
| `portrait.jpg` | Index, portrait | 3:4 |
| `case-mlb.jpg` | Case studies, Deloitte x MLB | 4:3 |
| `case-harvard.jpg` | Case studies, Harvard Global | 4:3 |
| `case-hormel.jpg` | Case studies, HEMA Hormel | 4:3 |
| `case-ama-intl.jpg` | Case studies, Deloitte X Adobe | 4:3 |
| `case-templeton.jpg` | Case studies, Templeton Business Ethics | 4:3 |
| `design-1.jpg`, `design-4.jpg`, `design-6.jpg`, `design-7.jpg` | Media & design, Seminole Solutions (campaign post, promotion flyer, re-brand, carousel) | 4:5, 4:5, 1:1, 4:5 |
| `design-2.jpg`, `design-3.jpg`, `design-8.jpg`, `design-donut-delivery.jpg`, `design-open-doors.jpg` | Media & design, Student Foundation posts | already added |
| `decks/design-*.pdf` | Media & design carousels (Great Give, Four words, Intern Spotlight) | already added; each opens to flip through |
| `seminole-1.jpg` … `seminole-3.jpg` | Seminole Solutions | 4:3 |
| `ama-1.jpg` … `ama-3.jpg` | AMA at FSU | 4:3 |

## Add a presentation to a case study

Each case study's photo frame can open its whole PowerPoint in a small window that visitors flip through.

1. In PowerPoint, choose **File → Save As (or Export) → PDF**.
2. Upload the PDF to the `decks/` folder with the matching name.

| File name | Case study |
|---|---|
| `case-mlb.pdf` | ICC Deloitte X MLB |
| `case-harvard.pdf` | Harvard Global Case Competition |
| `case-hormel.pdf` | HEMA Hormel Product Launch |
| `case-ama-intl.pdf` | ICC Deloitte X Adobe |
| `case-templeton.pdf` | Templeton Business Ethics |

Once a deck is there, its frame shows the first slide with a "View deck" label. Clicking it opens the slides with arrows, the keyboard (← →) or a swipe, plus a link to the full PDF. Cases without a PDF keep their photo frame. The slide viewer uses PDF.js (Apache 2.0), kept in `lib/pdfjs/`.

## Change colors

Every color is sampled from the desk photo and listed at the top of the `<style>` section (`--walnut`, `--burgundy`, `--manila`, `--cream` and so on). Change a value there and it updates everywhere.

## Fonts

Names and headings use Mallo Bold, numbers and small headings use Ruya, and body text uses Montserrat (from Google Fonts). Mallo Bold and Ruya are free **personal-use** downloads; Ruya's licence counts websites as commercial use. Commercial licences: roomspacecreativelab.com (Mallo Bold) and pekotype.com (Ruya).
