# Public Media Work

Claude plugins and agent tools for public media, built by [@mriechers](https://github.com/mriechers) out of digital production work at PBS Wisconsin. Most of what lives here is plugins: packaged skills that teach an agent one production job, such as drafting episode metadata, checking a graphic against the brand guide, or turning raw numbers into a report. A person reviews the output before anything is published.

## How the plugins ship

Station staff install the plugins from a single marketplace that works in Claude Code and on claude.ai. Each plugin is built in its own repo and tested in a pre-release channel. The marketplace pins the exact version it ships. Where a tool is general enough to help others in public media, it's published here.

## Public projects

<!-- BEGIN:public-repos -->
| Repository | Description | Language | Last push |
|---|---|---|---|
| [pbswi-claude-skills](https://github.com/public-media-work/pbswi-claude-skills) | Proven Claude workflows specific to digital production work at PBS Wisconsin. Vetted and tested by us, usable to anyone in the public media ecosystem! | Python | 2026-11-24 |
| [pbswi-core-skills](https://github.com/public-media-work/pbswi-core-skills) | Crucial, daily-driver skills — original or adapted with citations — that make life easier working in public media. |  | 2026-11-24 |
<!-- END:public-repos -->

## Plugins and tools

Most of the plugins are private for now. They touch internal data, unpublished content, or shared station accounts, so they stay closed until they've been reviewed. Here's what they do, by area.

<!-- BEGIN:capabilities -->
**Analytics and reporting.** A central store for the station's digital numbers across platforms, with skills that turn it into reports. Tools that judge video performance by public-media goals, not raw view counts alone. A crawler that checks a large website for rendering bugs, accessibility problems, and leftovers from old migrations.

**Social and scheduling.** Tools that draft posts from newly published stories, show how each post will look on each platform, and hold everything in a queue until a person approves it. Nothing goes out on its own.

**Editorial and metadata.** A plugin that takes one caption file and produces an episode brief, a formatted transcript, chapter markers, draft metadata, and an editorial review of it all. Copy-editing skills that apply house style to titles, descriptions, keywords, and transcripts, and that know where a department is allowed to differ. Skills that keep program records accurate on the outside databases that list them. A planning view that shows what still needs a slot on the content calendar. Automations that keep production tasks and the content calendar in step with the notes people work from, and that cut down on time-tracking busywork.

**Design and brand.** Brand guidelines turned into machine-readable rules and design tokens, plus skills that answer a style question with a citation or review a page or graphic against the guide.

**Research and AI safety.** A research desk for sourced, verified background research, set up so working files stay on the machine where they were made. Guidelines for how agents should behave, where each rule cites the source it rests on and every change records how much AI was involved.

**Operations.** Everyday tooling: checks on which agent skills run where, helpers for the digital asset library, and an archive of production run data used to measure how the public tools perform.

Some of this will go public once it's cleared. When it does, it moves to the table above.
<!-- END:capabilities -->

<!-- last-refreshed: 2026-12-08 -->
