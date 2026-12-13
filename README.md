**Live:** https://rianbansal.github.io/class-page-redesign/ · **Phone view:** https://rianbansal.github.io/class-page-redesign/phones.html

![Desktop](screenshots/1-desktop.png)
![Phone](screenshots/2-phone.png)

# Class page redesign: what I changed and why

The page's job hasn't changed: it's a student's home for one class, where they see what's new, what's due, and get to everything else. I kept every feature and changed how the page is organised.

**1. Twelve tabs became three groups.**
The old row of 12 equal tabs had no order, and on a phone it can't fit. AI Playground and Anonymous Feedback each had their own one-off styling. I sorted the sections by what a student is trying to do: **Learn** (Material, Shorts, Tutorials, Coding), **Classwork** (Assignments, Quizzes, Forms, Grades) and **Discuss** (Forum, Anonymous feedback). On desktop they sit in a left sidebar that stays put as you scroll. It has room for counts and status ("1 due", a green dot when feedback is open), and new sections can be added without a redesign.

**2. "Upcoming" now shows what's actually coming up.**
The old "Upcoming" box held three generic links (To-do, Quizzes, Class material) that repeated the tabs and had no dates. It's now **Due soon**: real items with a date tile, the type, and the deadline. The closest deadline is tinted orange. That's what a student opens this page to check.

**3. Less header, clearer details.**
The tall blue banner took up a lot of the screen, and its details were run together in one line ("Sem B.Tech-BT+MCE-SectionA5 · RCA (DC-I) · CY-202"). The new header is compact: a class badge, the title, then three labelled facts (teacher, batch and section, room). People now shows faces instead of a bare count, and Leaderboard sits next to it.

**4. Empty states no longer take a full row.**
Attendance used a full-width bar to say "No attendance recorded yet". It's now a small card in the side column that explains when attendance will appear.

**5. Tuffy shows up where it helps.**
"Learn with Tuffy" used to be a button that didn't say what it does. Now it's a card with prompts about this class ("Quiz me on the latest notes"), and shared files get a **Summarise with Tuffy** action. That puts the AI next to the material it can help with.

**6. Posts are easier to scan and act on.**
- The pinned test post was a huge card with an orange top border. It's now a slim yellow strip that students can hide.
- Posts are grouped under "This week" and "Earlier". Teachers get a role label.
- Classwork posts look different from plain announcements: they show a due date and an Open button.
- Files show their type, size, **Preview** and Download.
- There's a comment box right under each post, so commenting takes one step instead of a click first.
- Search and filter chips (All, Announcements, Material, Classwork, Questions) sit together at the top of the stream. Press "/" to jump to search.

**7. A real phone layout.**
- Below 760px the sidebar becomes a **bottom tab bar** (Stream, Classwork, Tuffy, Material, More), within reach of your thumb.
- **More** opens a sheet with every section in the same three groups, plus attendance.
- Due soon becomes a row of cards you swipe sideways. The filter chips scroll sideways too.
- Long text is cut short with "…" instead of wrapping into tall blocks.
- Tablets get the sidebar plus a two-card summary row.

**8. One colour system and one typeface.**
The old page used orange, green, purple and teal with no clear meaning. Now each colour has one job:
- **Blue**: navigation and main actions
- **Violet**: AI only
- **Orange**: deadlines only
- **Green**: open or live
- **Yellow**: pinned

Everything uses Plus Jakarta Sans on a soft grey background with white cards. Spacing follows a 4px grid. Text meets WCAG AA contrast, buttons and links are at least 40px tall, keyboard focus is visible, and the HTML uses proper landmarks and ARIA labels.

*Placeholder data: the assignment post, the two Due soon items and the people avatars are sample content to show those states. Everything else comes from the original screen.*
