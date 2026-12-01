# GISSP E-Book Shelf

A browsing site for the GISSP library's e-book collection. Students read in the Books app on their iPads and use this site to find books, keep a reading log and write reviews.

## What it does

- **Browse.** Anyone can search, filter by mood, level and type of book, and open a book card (summary, tags, "Read this if you like…", "Try one of these next").
- **Sign in.** Students tap their name and type the same password they use for Final Draft. The class list and passwords are shared with Final Draft (`writing-submission`), so add or change students there.
- **My shelf.** Each student can mark books as *Want to read*, *Reading now* (with a "how far are you?" slider) or *Finished*. Only the student and the teacher can see a student's shelf.
- **Reviews.** Students give 1–5 stars and write a short review. Reviews stay hidden from the class until a teacher publishes them. If a student changes a published review, it goes back to the teacher for checking.
- **Teacher view.** Sign in with a teacher email (the same accounts as Final Draft) to publish or send back reviews and see each student's reading.

Add `?demo` to the address to try everything without touching the real data (saves in that browser only; student password `demo123`).

## Adding a book

1. Add a cover image to `covers/` named `<id>.jpg` (about 300 px wide).
2. Add an entry to `books.json` with the same `id`. Fields: `t` title, `a` author, `s` series, `fmt` type of book, `lv` level (1 lighter, 2 medium, 3 challenge), `sum` summary, `tags`, `likes`, and optionally `books` for a box set.
3. Commit. Cloudflare Pages redeploys automatically.

## Firebase

This site uses the **writing-submission** Firebase project. `firestore.rules` here is the complete rule set for that project (Final Draft's rules plus the `reading` and `reviews` collections). If you change rules for either site, paste the whole file into Firebase → Firestore → Rules.

Teacher emails are listed in two places, which must match: `CONFIG.teacherEmails` in `index.html` and `isTeacher()` in `firestore.rules`.
