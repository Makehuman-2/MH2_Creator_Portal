# Maintainer Guide: Approving Asset Submissions

> **Important:** **Never click "Merge pull request"** on asset submission PRs.

---

## Quick Approval (Via Actions Button)

1. Open the `[ASSET SUBMISSION]` PR and inspect **Files changed** to verify the asset and license.
2. Note the **PR Number** (e.g., `13`) and **Creator GitHub Username** (e.g., `makehumancreator`).
3. On the PR's right sidebar under **Labels**, apply **`approved`**.
4. Go to the **Actions** tab → **Publish Approved Asset to Release & Resource Folder** (left sidebar).
5. Click **Run workflow** (right side, keep branch on `main`), enter the **PR Number** and **Creator GitHub Username**, and click **Run workflow**.
6. Wait for the green checkmark (`✓`) to confirm the asset is published and the PR is closed automatically.

---


# Maintainer Guide: Manual Asset Approval & Publishing

This guide covers the exact steps to review, package, and publish community asset submissions in **Makehuman-2/MH2_Creator_Portal** (with GitHub's `pull_request_target` security block left enabled).

> **Important:** **Never click "Merge pull request"** on asset submission PRs. Keep `main` clean by packaging the asset into Releases, updating `resource/` and `manifest.json`, and closing the PR manually.

---

## Step 1: Inspect the Pull Request

1. Open the `[ASSET SUBMISSION]` PR under the **Pull requests** tab.
2. Click **Files changed** and verify:
   - Only valid asset files are included inside `assets/<type>/<asset_id>/` (e.g., `.target`/`.mhclo`, `.thumb`, and `pack_manifest.json`).
   - Note the **Target Mesh Base** (`hm08` or `common`) and **License** (`CC0`, `CC-BY`, etc.) from the PR description.
   - No malicious scripts or unrelated repository files were modified.

---

## Step 2: Clean & Re-Zip the Asset

1. Download the submitted files from the PR branch.
2. Clean up the folder before zipping:
   - Remove `pack_manifest.json`.
   - Remove duplicate preview images (keep only the actual asset files and one `.thumb` file).
   - Keep a copy of the thumbnail image (`<thumb_name>.thumb` or `.png`) aside for Step 4.
3. Zip the clean asset files into a `.zip` named using your repository convention:
   - Format: `hm08-<asset_name>.zip` (e.g., `hm08-Teeth_forward_daniflor.zip`).
   - Note the exact file size in **MB** (e.g., `0.57`) for `manifest.json`.

---

## Step 3: Upload the Zip to GitHub Releases

1. Go to **Releases** on the right sidebar of `Makehuman-2/MH2_Creator_Portal`.
2. Edit the release matching the asset's license tag (e.g., **`cc0`** or **`cc-by`**).
3. Drag and drop `hm08-<asset_name>.zip` into **Attach binaries** and click **Update release**.

---

## Step 4: Upload Thumbnail & Update `manifest.json` on `main`

1. **Upload the thumbnail:**
   - Open the **`resource/`** folder on `main`, click **Add file** → **Upload files**, upload your thumbnail file, and commit directly to `main`.

2. **Add the entry inside `"packs"` in `manifest.json`:**
   - Open **`manifest.json`** on `main` and click the **Edit (pencil)** icon.
   - Add a comma `,` after the previous entry's closing `}`, then paste the new entry mirroring the exact schema below:

```json
    "hm08-<asset_name>.zip": {
      "descr": "<Short description of the asset> by <Author Name>.",
      "url": "Makehuman-2/MH2_Creator_Portal/releases/download/<license-tag>/hm08-<asset_name>.zip",
      "base": "<hm08 or common>",
      "license": "<CC0 or CC-BY>",
      "author": "<Author Name>",
      "thumb": "https://github.com<thumb_filename>",
      "type": "<target | clothes | hair | eyes | skin | proxy>",
      "size": 0.00
    }
```

3. **Verify closing braces before committing:**
   - Ensure the last entry inside `"packs"` does **not** have a trailing comma.
   - Ensure the bottom of `manifest.json` ends with **`  }\n}`** (closing `"packs"` and the root JSON object).
   - Commit directly to `main`.

---

## Step 5: Label & Close the Pull Request

1. Return to the `[ASSET SUBMISSION]` Pull Request.
2. On the right sidebar under **Labels**, apply **`approved`**.
3. Leave a confirmation comment (e.g., `✅ Approved and published to the Creator Portal!`) and click **Close pull request**.

