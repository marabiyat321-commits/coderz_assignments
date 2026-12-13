Madar

Open the project folder in VS Code. Right-click index.html and choose Open with Live Server.

Files:

index.html is the home page. courses.html lists the courses. course.html shows the details of one course.

schedule.html shows class times. contact.html has contact details and common questions.

widgets/preview.html shows a lesson preview. It loads widgets/session-card.html inside it.

All pages use css/shared.css. The other CSS files style each page and the widgets.

The course guide is in assets/guide.pdf. The screenshots folder is for pictures of the site.

Shared parts:

All five main pages use the same header, menu, buttons, footer and help link.

The home page and the course list use the same course cards. The home page, course list, schedule and contact page share the same banner.

All five main pages use cards and badges. The preview also uses the badge style. The session card uses the card style.

Layout:

The course cards use three columns on desktop, two on tablets and one on phones.

On the home page, justify-items and align-items center each skill in its box. The DevTools box uses justify-self set to start and align-self set to end. This puts it at the bottom right in Arabic.

At a screen width of 1440px, the skills area has 1070px of space inside. The columns and gaps use 588px. This leaves 482px of free space.

The inside height is 230px. The rows and gap use 152px. This leaves 78px of free space.

I used justify-content and align-content to center the whole grid. If the columns fill the width, they cannot move sideways. The rows need extra height to move up or down.

The help link uses fixed so it stays on screen when I scroll.

The course summary uses sticky on desktop. It stops at the end of its section. The agenda heading also uses sticky. It stays at the top while I scroll through the meetings.

Link tests:

All 103 links matched links.csv. The schedule and lesson plan links opened the right sections. The PDF downloaded correctly. Tab moved between links. Enter opened the selected link.

I started each frame test from course.html.

_self opened the course list inside the small frame.

_parent opened the schedule in place of the preview. The course page stayed open.

_top opened the contact page in the whole window.

noopener stops the new tab from controlling the tab that opened it. noreferrer does the same and also hides the address of the previous page.

Problems and fixes:

The weekly table was too wide for a phone. I used overflow-x set to auto on the box around it. At 390px, the table scrolled sideways and the page stayed in place.

The orange outline was too close to the links. I had set the gap to 3px. I changed it to 4px on the main pages and 2px on the session card. I checked both values in the CSS. I also pressed Tab to check the outline.
