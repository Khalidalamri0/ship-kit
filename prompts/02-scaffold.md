# Prompt 02: Scaffold the whole skeleton

Run inside your coding agent, in an empty project folder that already has your filled-in `CLAUDE.md`.

---

```
Read CLAUDE.md first. Then scaffold this project end to end.

Before writing any code, give me a plan:
- folder structure
- every package you will install, with the reason
- environment variables needed
- the order you will build things in
Wait for my approval.

After I approve:
1. Set up the project with the stack in CLAUDE.md. Use the official CLI for each tool.
2. Create every screen/page from the one-pager as a placeholder with real navigation between them.
3. Set up the database schema from the data model, with a migration.
4. Wire auth end to end: sign up, sign in, sign out, protected routes.
5. Add one health-check API route and call it from the app.
6. Add the analytics SDK and fire `app_opened` and `screen_viewed`.
7. Add a `.env.example` with every variable and a comment for each.
8. Update CLAUDE.md: commands, project map, anything I should know.

Stop when the app runs and I can sign up, sign in and navigate every placeholder screen.
Then list exactly what I need to do manually (accounts, keys, dashboards).
```

---

**Why it works:** you get a running, navigable skeleton with auth and analytics on day 1. Every feature after this is filling in a screen that already exists, which keeps each step small and reviewable.
