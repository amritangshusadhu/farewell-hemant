# Farewell Kudoboard for Hemant (IKEA Account)

A one-page farewell board where colleagues post messages, memories, photos and video messages, each on an eCard they choose.

**Files**
| File | What it is |
|---|---|
| `index.html` | The whole board (design + logic). This is what GitHub Pages serves. |
| `supabase-setup.sql` | One-time database setup script (run in Supabase). |
| `README.md` | These instructions. |

**Why you need Supabase:** GitHub Pages only serves static files and can't store anything visitors post. Supabase is a free hosted database that keeps the messages and uploaded photos and videos so everyone sees the same board. Until you connect it, the page runs in **preview mode**: it still works, but posts are saved only in your own browser.

---

## Part A: Set up the database (≈10 minutes, free)

1. Go to **https://supabase.com** → **Start your project** → sign in with GitHub.
2. Click **New project**. Name it `hemant-kudoboard`, set a database password (save it somewhere), choose a region close to you (e.g. *Mumbai* or *Singapore*), then click **Create new project**. Wait about 2 minutes.
3. In the left menu open **SQL Editor** → **New query**. Paste the full contents of `supabase-setup.sql` and click **Run**. You should see *"Success. No rows returned"*.
4. Open **Project Settings** (gear icon) → **API** (in newer dashboards: **API Keys**, plus **Data API** for the URL). Copy:
   - the **Project URL**, e.g. `https://abcdxyz.supabase.co`
   - the **anon public** key (or the **publishable** key, which starts with `sb_publishable_`)

   ⚠️ Never use the `service_role` / secret key in the page.
5. Open `index.html` in any text editor (Notepad, VS Code), find the `CONFIG` block near the bottom, and replace the two placeholders:
   ```js
   supabaseUrl: "https://abcdxyz.supabase.co",
   supabaseKey: "eyJhbGciOi... (your anon key)",
   ```
   Save the file.

> The anon/publishable key is **meant** to be public. The security rules created by the SQL script only let visitors *read* and *add* posts. They can't edit or delete anything.

---

## Part B: Publish on GitHub Pages (≈5 minutes)

1. Sign in at **https://github.com** (create a free account if you don't have one).
2. Click **+** (top right) → **New repository**.
   - Repository name: `farewell-hemant` (this becomes part of the link)
   - Visibility: **Public** (free GitHub Pages requires a public repo)
   - Click **Create repository**.
3. On the new repo page, click **uploading an existing file** (or **Add file → Upload files**).
   Drag in `index.html` (and optionally `README.md`). Do **not** upload anything with passwords.
   Click **Commit changes**.
4. Go to **Settings** → **Pages** (left sidebar).
   - Under **Build and deployment → Source**, pick **Deploy from a branch**.
   - Branch: **main**, folder: **/ (root)** → **Save**.
5. Wait 1–2 minutes and refresh the Pages settings. You'll see:
   **"Your site is live at `https://<your-username>.github.io/farewell-hemant/`"**
6. Open the link, post a test message, and check that it appears. Then share the link by email or Teams with everyone.

**To update the page later:** open `index.html` in the repo → pencil icon (Edit) → make changes → **Commit changes**. The site updates in about a minute.

---

## Part C: Running the board

- **Remove a post** (spam, test posts, duplicates): Supabase → **Table Editor** → `kudos_posts` → select the row → **Delete**. For uploaded files: **Storage** → `kudos-media`.
- **Download everything for Hemant** at the end: Table Editor → `kudos_posts` → **Export → CSV**. Photos and videos are under Storage → `kudos-media`.
- **Close the board for new posts**: in the SQL Editor run
  `drop policy "Anyone can add kudos" on public.kudos_posts;`
  The board stays readable, but nobody can add more.
- **Free-tier notes:** Supabase's free plan includes about 1 GB of file storage (enough for dozens of short videos) and pauses projects after about a week with **no** activity. If the board goes quiet, open the Supabase dashboard and click **Restore**.

## Customising

All the text is in plain HTML inside `index.html`: hero heading, subtitle, footer and ribbon words. eCard names and emojis are in the `CARDS` list in the script. If you rename or add a card `id`, add it to the `card_ok` list in the SQL too.

## Good to know

- The link is **public**: anyone who has it can view and post. Ask contributors not to share client-confidential information, and check that a public page fits your company's guidelines.
- Videos recorded in the browser are limited to 2 minutes. Uploads are limited to 50 MB per video and 10 MB per photo.
- For long or high-quality videos, contributors can upload to YouTube (unlisted), Loom or Vimeo and paste the link instead. Those play right on the board.
