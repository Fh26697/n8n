# Vertex thinking level probe

Purpose: check which thinking levels (Gemini) and effort values (Claude) Vertex AI accepts.
The workflow calls the Vertex REST API directly. It does not use the Vertex Chat Model node, so the node's own validation does not hide API results.

- Trigger: manual.
- Credential: "Google Service Account account" (type Google Service Account API). Turn on "Set up for use in HTTP Request node" and add the scope `https://www.googleapis.com/auth/cloud-platform`.
- Claude models must be enabled in Model Garden first.

How to test:
1. Import `workflow.json`.
2. Edit the values at the top of the "Test matrix" node (project, location, models).
3. Run the workflow. The "Evaluate" node shows one row per model and level: `status`, `accepted`, `thinkingTokens`, `error`.

HTTP 400 with an "invalid value" error means the model does not accept that level.
