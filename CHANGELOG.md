# Changelog

All notable changes to Anime Shelf, newest first. The version number is also shown in the app header.

## 2.10.1 - 2026-11-28
- Fixed: in the Suggest + pop-up the score buttons now light up when tapped (they were being saved but looked unselected). The app icon is now the comic-panels design on warm orange.

## 2.10.0 - 2026-11-28
- Filter bar: the search box now spans the full width on top, and below it Score, Added by and Sort are three dropdowns on one row.
- Suggestions: tapping + now asks where to put it (Done with a score, Now or Later). Tapping a suggestion's title or cover opens a quick-look card with the synopsis, episodes or chapters, genres, rating, status, seasons and an Add button.

## 2.9.0 - 2026-11-28
- New ✦ Suggest tab in both Manga and Anime, each with its own suggestions. It looks at your best-scored titles (S, A, B) in that space, finds what other readers or viewers of those titles recommend on AniList, and ranks them by how many of your favourites point to them. Each suggestion says why ("Because you liked …").
- Filter by status (Any, Ongoing, Completed) and by one or more genres; your most-liked genres are listed first. If a filter leaves few results, well-rated titles of that genre are added.
- Titles already on your shelf are never suggested. Tap + to add one to Later, or ✕ to hide it for good. "Refresh suggestions" at the bottom reloads them.
- Not shown in view-only mode.

## 2.8.0 - 2026-11-27
- New "Recheck statuses" button in the footer: looks up every title again on AniList (both Manga and Anime), shows the progress, and at the end lists what changed (e.g. Ongoing → Completed), anything not found, and anything that failed. You can stop it at any time.
- Each title now remembers when its status was last checked (shown on its page), and each space shows "Statuses last updated …" under the list, plus how many have never been checked.
- Automatic checks: titles marked Ongoing or Upcoming are re-checked in the background at most every 12 hours, a few at a time. Completed and Stopped titles are only re-checked with the button.

## 2.7.1 - 2026-11-27
- Fixed: the title suggestions were hidden inside the new add pop-up. They now show as a list under the name box again.

## 2.7.0 - 2026-11-27
- The add box is now a round + button fixed in the bottom-right corner. Tapping it opens the add box as a pop-up (close with ✕, by tapping outside or with the back button), and it closes by itself after you add a title. The page behind is just the list.

## 2.6.2 - 2026-11-27
- Removed the leftover 📖 / 📺 emoji from the list rows and the detail page, since each space only shows its own kind.

## 2.6.1 - 2026-11-27
- The Manga / Anime switch is now a single round button in the top corner showing the current space with a drawn icon (comic panels for manga, a screen with a play mark for anime). Tap it to switch.
- Sign out (or Sign in in view-only mode) and Install / Uninstall app moved to the footer.

## 2.6.0 - 2026-11-27
- Manga and Anime are now two separate spaces in the same app, switched with the big 📖 Manga / 📺 Anime buttons at the top, like switching profile. Each has its own colours (warm paper and orange for manga, cool blue for anime), its own lists, counts, search and filters, and the add box only adds to the space you are in.
- The app always opens on Manga.
- The old All / Anime / Manga filter is gone, since it is no longer needed.

## 2.5.0 - 2026-11-26
- View-only mode: the sign-in screen now has "Just look (view only, no sign-in)". It shows the whole shelf (covers, status, everyone's scores, where to read, synopsis and seasons) but nothing can be added or changed. The choice is remembered on that device, and a Sign in link at the top switches to the normal app.
- Only first names and scores are shared in view-only mode, never email addresses.

## 2.4.1 - 2026-11-26
- Manga now default to "Kindle" for where to read: new manga get it automatically when the box is left empty, and manga already on the shelf with an empty box are filled in. You can still change it per title.

## 2.4.0 - 2026-11-26
- Simpler list: each title is one clean row with its cover, name, a 📺 anime or 📖 manga icon, the year, a status symbol (✓ completed, ● ongoing, ■ stopped, ◌ upcoming) and your score (or ▶ / + for Now and Later).
- Tap a title to open a full-screen page. There you can edit the name, move it between Done, Now and Later, set your score, change where to watch, change the cover and delete it (if you added it). It also shows episodes or chapters, genres, the AniList rating, a short synopsis and the list of seasons. The phone's back button closes the page.
- The status now looks at the whole series, not one season: AniList sequel links are followed, so a series is Ongoing if any later season is airing or announced, and Completed only when all parts are finished. Manga and anime with the same title are checked separately.
- The matched AniList entry is remembered for each title. If a title matched the wrong thing, tap its cover on the detail page and pick the right entry.

## 2.3.0 - 2026-11-26
- New automatic publication status next to the year: ✓ Completed, ● Ongoing, ■ Stopped (cancelled, discontinued or on hiatus) or ◌ Upcoming. It is looked up from AniList (Jikan as backup) when you pick a title, filled in for the titles already on the shelf, and ongoing titles are re-checked so they turn to Completed when they end.
- Titles added without picking a suggestion get it too, matched by name.

## 2.2.0 - 2026-11-03
- New "Now" category for what you are currently watching or reading. The three groups use short labels with symbols so they fit on a phone: ✓ Done (finished, with scores), ▶ Now (in progress) and + Later (to watch or read in the future).
- Move titles along as you go: "▶ Start" on a Later title moves it to Now, and "Done ✓" on a Now title moves it to Done, where you give your score.

## 2.1.0 - 2026-11-03
- Anime and manga now have different row colours so you can tell them apart at a glance: a soft blue with a blue edge for anime, a soft warm orange with an orange edge for manga (darker versions in dark mode).

## 2.0.0 - 2026-11-03
- Shared shelf: you and a friend now use the same list. Each title records who added it, and every person gives their own score. Your score is the big badge you tap to change; other people's scores show next to it with their name.
- New "To watch / read" list for future reference. Add a title as "To watch / read" (no score needed) and tap "Done" when you have seen it to move it to the shelf.
- "Added by" filter, and the score filter and sorting use your own score.
- Sign-in with Google is now needed to open the app. Only the Google accounts on the shelf's allowed list get in, and they cannot see anything else of yours (the Control Room and Library are separate).
- Anything you had saved on a device before this version is moved to the shared shelf the first time you sign in.
- Only the person who added a title can delete it. Anyone can edit where to watch and the cover.

## 1.0.0 - 2026-11-03
- First release. A shelf for your anime and manga with three columns: name, score (S, A, B or C) and where to watch or read.
- Type the name and the app suggests matches with their cover (from AniList, with Jikan/MyAnimeList as a backup). Pick one, or just add the name and the best match is used as the cover automatically. Tap a cover to choose a different one.
- Filter by Anime or Manga and by score, search by name, sort by score or name.
- Syncs between your devices when you sign in with Google (same allowed list as the Control Room). Always saved on the device first, works offline for the list.
- Installable, with an install button and the hosting note in the footer.
