# Maintainer Guide: Approving Asset Submissions

This guide covers the exact steps to review, approve, and publish community asset submissions in **Makehuman-2/MH2_Creator_Portal**.

> **Important:** **Never click "Merge pull request"** on asset submission PRs. The automation packages the files into the `portal-assets` GitHub Release, updates `manifest.json`, saves the thumbnail to `resource/`, credits the creator, and closes the PR automatically.

---

## Standard Approval Checklist

1. **Open the Pull Request**
   - Go to the **Pull requests** tab and open the `[ASSET SUBMISSION]` PR.

2. **Inspect the Files**
   - Click the **Files changed** tab and verify:
     - All files are inside `assets/<type>/<asset_id>/` (asset file, `.thumb`, and `pack_manifest.json`).
     - No unexpected scripts, workflows, or unrelated repository files were modified.
     - `pack_manifest.json` has valid metadata (`id`, `name`, `type`, `license`, `author`, `files`).

3. **Approve the Asset**
   - Return to the **Conversation** tab.
   - On the right sidebar, click **Labels** and select **`approved`**.

4. **Verify Publishing**
   - Go to the **Actions** tab and confirm **Publish Approved Asset to Release & Resource Folder** completes with a green checkmark (`✓`).
   - Refresh the PR page to verify that it is **Closed** with the automated confirmation comment.

---

## Backup Method: Manual Workflow Trigger

If adding the `approved` label fails to trigger the workflow (for example, due to GitHub `pull_request_target` event policy restrictions), trigger the workflow manually:

1. Note the **PR Number** (e.g., `15`) and the **Creator's GitHub Username** (e.g., `DanielGitFlor`).
2. Add the **`approved`** label to the PR so it remains tagged properly.
3. Go to the **Actions** tab and select **Publish Approved Asset to Release & Resource Folder** on the left sidebar.
4. Click the **Run workflow** dropdown button on the right (keep branch set to `main`).
5. Enter the **PR Number** and **Creator GitHub Username**, then click **Run workflow**.
6. Wait for the green checkmark (`✓`) to confirm the asset is live and the PR has been closed.

---

## Troubleshooting: `pull_request_target` Blocked by Policy

If adding the `approved` label fails immediately with *"GitHub restricts `pull_request_target` on public repositories by default"*:

1. Go to **Organization Settings** (`Makehuman-2` → **Settings** → **Actions** → **Policies**) or **Repository Settings** (`MH2_Creator_Portal` → **Settings** → **Actions** → **General**).
2. Configure or update the **Actions event policy** to explicitly allow **`pull_request_target`** for `MH2_Creator_Portal`.
