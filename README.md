# Weekly Report Studio 0.1.1
[Chinese guide](README.zh-CN.md)

![Cover](pro.mira/assets/cover.png)

In Mira, choose Add your own → Add from local folder. Select the folder containing plugin.json and open Weekly Report Studio in Apps.

Add items manually or request up to 100 recent session summaries and select titles. Weeks use the last update time. Older weeks may be incomplete. Add results, plans and risks, preview four templates, then copy Markdown. The polish action tries to append to an empty composer when supported. Copy the full prompt otherwise. Nothing is sent automatically.

Only session:read is requested. No message bodies or network dependencies. Weekly drafts and the latest 20 exports use Mira plugin storage with user scope requested. Standalone demo mode uses sample data and browser localStorage. Back up your report if saving fails.

Run mirasim-publish plugin check . and mirasim-publish plugin pack . ../dist/weekly-report-studio from the source directory.
