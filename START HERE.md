# Install your redesigned GitHub profile

The ZIP contains a ready-to-upload `upload-to-github/` folder plus this guide, a local preview, and a **private** approval checklist. Nothing has been published or edited on GitHub.

## 1. Preview and approve

- Extract the full ZIP to a folder on your computer.
- Open `profile-preview.html` in a browser and toggle Light / Dark. It is an offline approximation of GitHub's layout, not a live GitHub rendering.
- Review the private checklist and verify the public-safe wording. Do **not** upload the checklist, preview, or installation guide.

## 2. Upload only the public files

1. Open [your profile repository](https://github.com/ellysheppard9630/ellysheppard9630) while signed in. Its name already matches your username.
2. Keep a backup of your current README by opening it, clicking Raw, and saving or copying its text separately. Git history also preserves prior commits.
3. On the repository's default branch, choose **Add file → Upload files**. Drag the `assets` folder from `upload-to-github/` into the upload area. Confirm that paths start with `assets/` (not `upload-to-github/assets/`).
4. Enter the commit message `Add portfolio graphics` and commit once you're ready. If you prefer a review before publishing, upload to a new branch and keep it unmerged until you approve. A branch of a public repository is still public, so never put the private checklist there.
5. Open the existing root `README.md`, choose the pencil (Edit), and replace its contents with those from `upload-to-github/README.md`. Check Preview, then commit `Redesign profile README`. If you used a branch, make both commits on that branch, review its rendered README, and merge only on approval.
6. Visit [your profile](https://github.com/ellysheppard9630) and test the project links and appearance in light and dark modes. The headers use GitHub's documented `<picture>` feature; project illustrations and badges have self-contained backgrounds and are readable in either mode. Depending on browser/system theme, GitHub may display the fallback header.

Alternatively, from a local clone of your existing repository, copy `README.md` and the `assets` directory into the clone; inspect `git diff` and `git status`, commit, and push when approved. Do not copy the other ZIP files into the clone.

## 3. Optional profile settings

Your five existing public project pins already match the portfolio. Keep them. Recommended order: AI Force, Integration Patterns, Skill Guard, PLG Pivot, Product Leadership Playbook. A sixth pin is available for a future project when it is actually public.

Optional sidebar bio (under GitHub Settings → Public profile):

> Director of Product Management | Applied AI | Enterprise Platforms | Technical Product Strategy

This keeps your actual title while broadening your positioning.

## Maintenance

All graphics are local static SVGs. No third-party badge service, scripts, analytics, external image requests or API tokens are required. To add a project, add its public repository link and graphic in `assets/projects/`, then add a new table row. Edit both header SVGs together if your role changes.

GitHub reference: https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/quickstart-for-writing-on-github
