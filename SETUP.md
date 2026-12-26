# NEBULA.exe setup

## Files

```text
README.md
SETUP.md
assets/
  nebula-banner.svg
  terminal.svg
  orbit-footer.svg
  animated-galaxy.svg
.github/
  workflows/
    snake.yml
```

The four SVGs are self-contained artwork. They use SVG shapes and CSS animation, with a reduced-motion fallback. GitHub controls image rendering and caching, so animation can vary by viewer and theme.

## Upload to GitHub

1. Sign in to GitHub as **gurunesa28-cmd**.
2. Open [the profile repository](https://github.com/gurunesa28-cmd/gurunesa28-cmd). If it does not exist, create a **public** repository named exactly `gurunesa28-cmd` and initialize it with a README.
3. Extract the ZIP. Copy the **contents** of the `nebula-profile` folder into the root of that repository. Keep the `assets` and `.github/workflows` directory structure. If the repository already has a README or workflow with the same name, review and back it up before replacing it.
4. Commit the files to the repository's default branch.
5. Open **Actions**. If GitHub asks to enable workflows, enable them for this repository. Select **NEBULA contribution snake**, then **Run workflow** on the default branch.
6. Wait for the run to finish successfully. It creates or updates the `output` branch containing `nebula-snake.svg`.
7. Visit [your GitHub profile](https://github.com/gurunesa28-cmd). GitHub displays the repository's root README on your profile.

## Upload using Git on Windows

After extracting the ZIP, open PowerShell inside the extracted `nebula-profile` folder. The following commands clone the existing profile repository into a sibling folder and copy the package into it. Choose a different clone folder name if `nebula-profile-upload` already exists.

```powershell
$source = (Get-Location).Path
Set-Location ..
git clone https://github.com/gurunesa28-cmd/gurunesa28-cmd.git nebula-profile-upload
Set-Location nebula-profile-upload
git status
```

Review existing files first. The next command replaces matching files in the clone, including `README.md` and `.github/workflows/snake.yml` if present.

```powershell
Get-ChildItem -LiteralPath $source -Force | Copy-Item -Destination . -Recurse -Force
git status
git add README.md SETUP.md assets .github/workflows/snake.yml
git diff --cached --stat
git commit -m "Build NEBULA.exe cosmic profile"
git push
```

Then run the workflow from the Actions tab as described above. If the repository did not exist yet, create it in step 2 first. If Git prompts for sign-in, follow GitHub's normal sign-in flow.

## Workflow behavior

The workflow runs daily at 03:17 UTC and can also be started manually. It uses the built-in `GITHUB_TOKEN` with `contents: write` to publish the generated SVG to `output`. No personal access token is required for the standard public profile setup.

If the run fails, check the job log. Confirm Actions are enabled, the repository or organization allows the referenced actions, the workflow token can write repository contents, and branch rules permit updates to `output`. Organization policies can override repository settings. Re-run the workflow after resolving the issue.

The README's snake image uses the raw file on `output`. It will be missing until the first successful run. Do not manually edit the generated branch because the workflow updates its contents.

## External images

The stats and language cards use the public GitHub Readme Stats service, skill icons use Skill Icons, and the static contribution chart uses GitHub Chart API. These services receive the public username and can be unavailable or rate-limited. If a card fails temporarily, retry later. The GitHub profile itself remains the authoritative source for activity. GitHub Readme Stats also documents self-hosting for more control.

## References

- [GitHub profile README guide](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme)
- [GitHub Readme Stats](https://github.com/anuraghazra/github-readme-stats)
- [Skill Icons](https://github.com/tandpfun/skill-icons)
- [Contribution Snake](https://github.com/Platane/snk)
- [GitHub Chart API](https://github.com/2016rshah/githubchart-api)
