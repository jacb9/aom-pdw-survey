# AoM 2027 PDW survey: setup

Three files:

- `index.html` is the whole survey website: welcome page, three background questions, the three parts in random order with items in random order inside each part, and a thank-you page.
- `supabase_setup.sql` creates the database table, the one function the website uses to save answers, and an analysis view.
- `README.md` is this guide.

## 1. Create the database (about 10 minutes)

1. Sign in at supabase.com and create a new project. The free tier is enough. Pick a region near most respondents (e.g., Canada Central or EU Central).
2. Open **SQL Editor → New query**, paste the full contents of `supabase_setup.sql`, and click **Run**.
3. Open **Project Settings → API**. Copy the **Project URL** and the **anon public** key.

## 2. Connect the website

Open `index.html` in a text editor and fill in the two lines near the top of the script:

```js
const SUPABASE_URL = "https://YOUR-PROJECT.supabase.co";
const SUPABASE_ANON_KEY = "eyJ...";
```

The anon key is meant to be public. Respondents can only call the save function: they cannot read, list or delete any responses, including their own. Never put the **service_role** key in the file.

If the two lines are left blank, the site runs in demo mode: everything works, but answers stay in the browser and are not sent.

## 3. Put it online

Any static host works, because the site is a single HTML file:

- **Netlify Drop** (app.netlify.com/drop): drag the `survey` folder onto the page. You get a URL in seconds.
- **GitHub Pages**: commit `index.html` to a repository and turn on Pages.
- **U of T web space**: upload `index.html` as is.

Put the URL in the registration confirmation.

## 4. What is saved

One row per respondent in the `responses` table. Answers are saved after every screen, so people who stop partway still leave usable data. `completed` marks whoever reached the end. No name, email or IP address is stored in the table. Supabase's own request logs keep IP addresses for a short period, so mention that in the ethics application.

For analysis, the `responses_long` view has one row per respondent × role × item:

| column | meaning |
|---|---|
| `role`, `role_position` | author / reviewer / editor, and whether that part came 1st, 2nd or 3rd |
| `item`, `item_position` | proposal row number (1–12), and the position it was shown in (1–12) |
| `q1_acceptable` | ok / not_ok |
| `q2_pct_field_ok` | lower bound of the 20-percent bin chosen: 0 (0–19%), 20, 40, 60 or 80 (80–100%) |
| `q3_pct_third_order` | same bins (authoring: researchers like you; reviewing/editing: authors' beliefs about reviewers/editors) |
| `q4_would_disclose` | yes / no / would_not |
| `q5_pct_colleagues_disclose` | same bins |
| `q6_receiving_end` | items 4, 5, 8 and 12 only |
| `subfield`, `career_stage`, `editor_role` | background answers |

The optional open question is saved in the same `answers` column, so the table needs no change. To read the answers, run `supabase_open_view.sql` once in the SQL Editor. It creates a `responses_open` view with one row per respondent who wrote something: the text (`story`), who was involved (`involved`), and whether LLM use was `confirmed` or `suspected` (`certainty`). Screen the stories for identifying details before showing any in the session.

Download either view from **Table Editor → (view name) → Export to CSV**, or query it in the SQL Editor. The `timing` column holds seconds spent per screen, for the speeding screen.

## 5. Before launch

- Test with a few colleagues, then delete their rows: `delete from responses;`
- If the wording changes, edit the `ITEMS` list and question text in `index.html`, and change `SURVEY_VERSION` so returning browsers start fresh.
