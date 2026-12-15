# profile-header

The Class Organizer profile header: 19 avatar frame designs in one self contained HTML file.

Every design is a `[data-f="<name>"]` block that dresses the avatar ring and the name, plus an
`svg.fx-<name>` layer for its motion. Art is inlined (SVG, or a WebP data URI for the painted
plates), so the page needs no external images.

Designs: lofi, girly, sketch, manga, web, coq, moroc, gotham, venom, ronin, chess, case, bond,
orbit, ironman, cyber, ice, aurora. The switcher at the bottom of the page cycles them; it is a
demo control and can be removed when the design is wired into the app.

Frames run at every width. On phones (max width 720px) the avatar becomes a centred circle and
the name sits below it, so the frame has something to sit on.
