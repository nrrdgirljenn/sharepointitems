# OGE Delivery Studio

A personal delivery studio app in a dark "Midnight Neon" style. It runs as a
Claude artifact page (it saves its data and uses the Microsoft 365 connector
through the artifact runtime), so this folder is a backup copy of the source.

- `index.html`: the studio app.
  - **Today**: greeting, quick actions, deliveries in flight, offerings, notebook templates.
  - **Deliveries**: customize with add-ons (Branding kit, Skills, Quality gates,
    Training, Value report, Hypercare), tone, depth, audience, and move each one
    through Intake → Build → Quality check → Delivered.
  - **Library**: offerings in Starter, Growth and Enterprise tiers; "Scale up"
    copies an offering into the next tier.
  - **Notebooks**: builds a Copilot Notebook kit: a OneDrive folder with
    *Client brief.docx* and *Starter prompts.docx*, plus a setup checklist.
    Creating the notebook itself stays manual, because Microsoft offers no
    public API for it.
- `mockups/`: the two design directions (Holo Lilac light, Midnight Neon dark)
  as Design canvas files.

## Runtime setup (as declared on the artifact)

- `db` rules: `offerings`, `deliveries`, `workspaces`, read and write by the owner only.
- `mcp`: connector `ms365`, tools `read_resource`, `sharepoint_create_folder`,
  `sharepoint_upload_file`.

Opened outside claude.ai, the page falls back to saving in the browser, and the
OneDrive kit is unavailable.
