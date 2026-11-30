# Vertex node thinking level test

Purpose: test the Thinking Level option of the Google Vertex Chat Model node on this branch.
Unlike `../vertex-thinking-levels`, this workflow uses the node itself, so it also tests the node code.

- Trigger: manual.
- Credential: "Google Service Account account" (type Google Service Account API).
- Needs an n8n instance that runs this branch.

How to test:
1. Import `workflow.json`.
2. Edit the models and levels in the "Test matrix" node. Set your project ID in the Vertex node.
3. Run the workflow.
4. Open the "Loop" node, output "done". It shows one row per model and level: `accepted`, `answer`, `error`.

The loop sends one item at a time. The model sub-node reads its parameters from the first item only, so a batch of more items would use one level for all of them.

Expected results from the direct API test on 2026-11-30:
gemini-3.5-flash rejects xhigh. gemini-4-neon rejects minimal. Both reject ultra with an API error.
