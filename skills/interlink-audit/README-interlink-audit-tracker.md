# Interlink Audit Tracker: README

This file goes alongside `interlink-audit-tracker.skill`. It isn't part of the skill package. Keep both
together when you share them.

## What the skill does

You give Claude five details about a WordPress site. Claude exports every post and page, scores how
well each one is linked from other content, and publishes **one tracker page** (an artifact) that keeps
its link from audit to audit. The tracker has these tabs:

- **Overview**: Critical items, posts with no links in, median links per post, internal links, links
  to missing URLs, each compared with the previous audit
- **Progress over time**: risk tiers for every audit, as a chart and a table
- **What changed**: what got better, what got worse, what's new, what was removed
- **Critical list**: every item nothing links to, and how long it's been that way
- **Link map**: an interactive network of all internal links
- **Broken links & sitemap**: links to old slugs or deleted pages, and gaps between the sitemap and the site
- **How it works**: the scoring rules and the data used

Run it again after you add links, and the same page shows the trend.

## What you'll be asked for

| Item | Where to find it |
|---|---|
| Site URL | Your public address, e.g. `https://example.com` |
| WordPress username | wp-admin > **Users > Profile**: the login name, not your email |
| Application password | wp-admin > **Users > Profile > Application Passwords**: type a name, click **Add New Application Password**, and copy it (it's shown only once) |
| Sitemap | Either **one sitemap with every link** (`/sitemap_index.xml` for Yoast or Rank Math, `/wp-sitemap.xml` for WordPress core, or `/sitemap.xml`) **or separate post and page sitemaps** (e.g. `/post-sitemap.xml` and `/page-sitemap.xml`). Saved XML files also work |
| Output folder | A folder on your computer for the exports and the tracker history |

Optional: earlier audit folders or a `tracker-history.json` (to continue an existing trend), and the
tracker's link from a previous run (to update the same page).

Your application password is stored only in `interlink-toolkit/wp_config.json` inside your output
folder. It's never shown in chat or on the tracker page. Don't share that file. You can revoke the
password in wp-admin at any time.

## Install the skill

**Before you start**
- Any Claude plan with skills: Free, Pro, Max, Team, or Enterprise.
- Turn on code execution: **Settings > Capabilities > Code execution and file creation** (in newer
  layouts it's called **Create and edit files**). On Team and Enterprise plans, an owner may need to
  allow code execution and skills under **Organization settings > Plugins & skills > Policy**.
- The **Claude desktop app** is recommended, so Claude can work in a folder on your computer.

**Steps**
1. Download `interlink-audit-tracker.skill`. **Don't unzip it or change the files inside.**
2. In Claude, open **Customize > Skills**.
3. Click **+**, then **+ Create skill**, then **Upload a skill**.
4. Choose `interlink-audit-tracker.skill`. If the file picker only accepts `.zip`, rename the file to
   `interlink-audit-tracker.zip` (it's the same package) and choose that.
5. Check that the skill is in your list and its toggle is on.

If the upload fails with "Missing required SKILL.md file" or a name mismatch, the package was changed.
Download the original `.skill` file again and upload that one.

**Share it with others**
- Team and Enterprise: in **Customize > Skills**, click **...** next to the skill, choose **Share**,
  and add people. They find it under **Shared with you** and switch it on.
- Organization owners: go to **Organization settings > Plugins & skills**, click **Add**, choose
  **Upload a skill**, and pick the `.skill` file. Everyone gets it.
- Any plan: send the `.skill` file together with this README.

**Update to a newer version:** remove or turn off the old version in **Customize > Skills**, then
upload the new `.skill` file. Your exports, audits and tracker history stay in your folder.

## Run it

1. In the Claude desktop app, start a task and **connect your output folder**.
2. Say: *"Build an interlink tracker for https://your-site.com"*.
3. Answer Claude's questions (the five items above). Claude checks them and tells you if anything is missing.
4. If Claude can't reach your site from its sandbox, it puts a launcher in your folder:
   - **Mac:** double-click `interlink-toolkit/run_scraper_mac.command`. If macOS blocks it, right-click
     the file, choose **Open**, then **Open** again.
   - **Windows:** double-click `interlink-toolkit\run_scraper_windows.bat`. If Python is missing,
     install it from python.org and tick **Add python.exe to PATH**.
   - Wait for **Export finished**, then reply *"export finished"* in Claude.
5. Claude publishes the tracker and summarizes the results.

**Next time** (for example, after adding links), say *"Update the interlink tracker"* in a task with
the same folder connected. Claude reuses your settings, adds a new snapshot, and updates the same page.

## What's inside the .skill package

| Folder | Contents |
|---|---|
A `.skill` file is a standard skill package (a zip) with this layout:

```
interlink-audit-tracker/
├── SKILL.md                      instructions Claude follows
├── scripts/                      code Claude runs
│   ├── check_inputs.py           checks the intake, lists what's missing
│   ├── wordpress_to_obsidian.py  original WordPress scraper (unchanged)
│   ├── wordpress_to_obsidian_v2.py  scraper wrapper: config file, app-password auth, dated runs
│   ├── sitemap_tools.py          reads one sitemap or separate post/page sitemaps
│   ├── interlink_audit.py        scores every page and post for one audit
│   ├── build_tracker.py          adds the audit to the history and renders the tracker page
│   ├── find_link_candidates.py   optional: finds places to add links
│   ├── build_link_plan.py        optional: validates and renders a link plan
│   └── requirements.txt          scraper packages (requests, beautifulsoup4)
├── references/                   docs Claude reads when needed
│   ├── data-requirements.md      the intake: what to ask for and where to find it
│   ├── workflow.md               step-by-step commands
│   ├── tracker.md                how snapshots and the tracker page work
│   ├── scoring.md                how risk scores and tiers are calculated
│   ├── map.md                    how the link map is built and read
│   ├── placement-rules.md        rules for link plans
│   ├── setup-for-teammates.md    plain-language setup and troubleshooting
│   └── script-changes.md         script versions and changes
└── assets/                       files copied into your folder or used in the output
    ├── tracker_template.html     the tracker page
    ├── map_template.html         the standalone map page
    ├── wp_config.example.json    the config format
    └── launchers/
        ├── run_scraper_mac.command   double-click export for Mac
        └── run_scraper_windows.bat   double-click export for Windows
```

## Troubleshooting

| Problem | Fix |
|---|---|
| "did not accept the username + application password" | Create a new application password and use your login name, not your email |
| "REST API was not found" or HTTP 403 | A security plugin blocks `/wp-json/`. Ask your site admin to allow it for logged-in users |
| "The sitemap could not be read" | Open the sitemap URL in a browser. If it shows a list of links, attach the XML file in Claude instead |
| The trend shows only one point | The trend appears after the second audit |
| The page link changed | Give Claude the old tracker link and it will update that page instead |
