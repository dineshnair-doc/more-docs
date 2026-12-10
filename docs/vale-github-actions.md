# Set Up Vale with a Style Guide and Run it in GitHub Actions

Vale is a command-line tool that checks documentation against a style guide. In this tutorial, you:

- Set up Vale on Windows with the Microsoft style guide. 
- Add your own custom rules.
- Run Vale automatically on every pull request with GitHub Actions.

You work with a short sample user guide for a fictional inventory management product. The guide contains deliberate style problems, so Vale has something to catch.

!!! note

    This tutorial uses a Vale package that implements the Microsoft Writing Style Guide. Microsoft doesn't maintain or endorse the package.

## Prerequisites

Before you start, make sure you have:

- A Windows computer. All commands in this tutorial are typed in Command Prompt.
- Vale installed. This tutorial was tested with Vale 3.29.0.
- Git installed.
- A GitHub account.
- A code editor, such as Visual Studio Code.

To check your Vale version, run:

```cmd
vale --version
```

![Command Prompt showing the Vale version](images/ValeGithub/valeversionoutput.png)

## Create the Project

### Create the Folder Structure

Create a folder for the project. You can name it anything. Open Command Prompt in that folder and create the `docs`, `styles`, and `.github\workflows` folders. The names must match exactly.

Then turn the project folder into a Git repository with `git init`, so you can push it to GitHub later.

![Commands for creating subfolders and initializing git](images/ValeGithub/valeconfig1.png)

Each folder has a job:

- `docs` holds the sample user guide.
- `styles` is where Vale looks for style rules.
- `.github\workflows` holds the GitHub Actions workflow. GitHub only looks for workflows in exactly this path.

## Configure Vale

### Create the Configuration File

Vale reads its settings from a file named `.vale.ini` in the folder where you run it. Create `.vale.ini` in the project root with this content:

```ini
StylesPath = styles
MinAlertLevel = suggestion
Packages = Microsoft

[*.md]
BasedOnStyles = Microsoft
```

Here is what each line does:

| Setting | What it does |
|---|---|
| `StylesPath` | The folder that holds style rules. |
| `MinAlertLevel` | The lowest severity Vale reports. `suggestion` shows everything. |
| `Packages` | The style packages that `vale sync` downloads. |
| `[*.md]` | Applies the settings to Markdown files. |
| `BasedOnStyles` | The styles Vale applies to those files. |

### Download the Microsoft Style

The Microsoft style isn't built into Vale. You download it as a package. Run this command from the project root:

```cmd
vale sync
```

Vale reads the `Packages` line in `.vale.ini`, downloads the Microsoft package, and unpacks it into `styles` folder. You see output like this:

![Output of the vale sync command](images/ValeGithub/valeconfig2.png)

Open the `styles\Microsoft` folder. It contains one `.yml` file for each rule, such as `Contractions.yml`.

![Folder showing the Microsoft rule files such as Contractions.yml](images/ValeGithub/valeconfig3.png)

Open one of the files to see what a rule looks like. Each rule is a short YAML file, and you write your own custom rules in the same format later in this tutorial.

![Contractions.yml open in the editor](images/ValeGithub/valeconfig4.png)

!!! warning

    Don't edit files inside `styles\Microsoft`. If you ever run `vale sync` again, it overwrites them. Make your changes in `.vale.ini` and in your own style folder instead.

## Check a Sample Document for Style Issues

### Create the Sample Document

Create a file named `inventory-guide.md` in the `docs` folder with the following content. The draft uses passive voice, filler words, and wording that the Microsoft style guide discourages.

```markdown
# Inventory Management User Guide

## Introduction

This guide is utilized to help you manage stock in ExampleInventoryProduct. Please read it carefully before you begin.

## Add a Product

In order to add a new product, Click on the Products menu. The Add Product form will be displayed by the system.

1. Enter the product name, SKU, etc.
2. Select a category e.g. Electronics.
3. Click on Save.

A confirmation message is shown when the product is saved.

## Set a Reorder Level

It is recommended that reorder levels are set for all fast-moving items. Basically, the system will send an alert when stock falls below the level.

## Run a Stock Report

Reports can be exported by the user in CSV format. Simply click on Reports, then select Stock Summary.
```

!!! warning

    The product name in this sample, ExampleInventoryProduct, is a placeholder. Use a placeholder in your own samples too, so you don't use someone else's trademark by accident.

### Run Vale

Run Vale on the file from the project root:

```cmd
vale docs\inventory-guide.md
```

Vale prints a table of alerts and a summary line:

![Vale output for the sample document before any custom rules](images/ValeGithub/valeconfig5.png)

### Understand the Alerts

Each line of output has four parts: the `line:column` position, the severity, the message, and the name of the rule that raised the alert. The rule name tells you which file in `styles\Microsoft` produced it.

| Severity | Meaning | Example from this run |
|---|---|---|
| error | A clear violation of the style guide. | `e.g.` should be "for example". |
| warning | Likely a problem. | "Click on" should be "select". |
| suggestion | A possible improvement. | Passive voice and heading capitalization. |

The Microsoft style caught UI verbs, wordiness, heading capitalization, passive voice, and the Latin abbreviation `e.g.` It missed some things in the sample, including "Please", "utilized", "etc.", "Basically", and "Simply". The next section adds custom rules for those gaps.

## Add Custom Rules

A custom rule is a YAML file in your own style folder. In this section, you create three rules.

### Create the Custom Style Folder

```cmd
mkdir styles\Custom
```

### Rule 1: Flag a Word

Create `styles\Custom\Please.yml` with this content:

```yaml
extends: existence
message: "Avoid 'please' in instructions. State the step directly."
level: warning
ignorecase: true
tokens:
  - please
```

Each line does one job:

| Line | What it does |
|---|---|
| `extends: existence` | Flags certain words when they appear. |
| `message` | The text Vale shows in the output. |
| `level` | The severity: suggestion, warning, or error. |
| `ignorecase: true` | Also catches "Please" at the start of a sentence. |
| `tokens` | The list of words to look for. |

Vale only loads styles that are listed in `BasedOnStyles`, so a rule file does nothing until you add the style to `.vale.ini`. Update the file:

```ini
StylesPath = styles
MinAlertLevel = suggestion
Packages = Microsoft

[*.md]
BasedOnStyles = Microsoft, Custom
```

Run Vale again:

```cmd
vale docs\inventory-guide.md
```

A new alert appears on line 5, and the summary changes to 2 errors, 6 warnings, and 15 suggestions.

![Vale output showing the Custom.Please alert on line 5](images/ValeGithub/valeconfig7.png)

### Rule 2: Flag Several Words

Create `styles\Custom\Filler.yml`:

```yaml
extends: existence
message: "Remove the filler word '%s'."
level: warning
ignorecase: true
tokens:
  - basically
  - simply
  - etc
```

This rule is the same type as the first one. It has two differences:

- The `tokens` list has three words, so one rule watches for all of them.
- `%s` in the message is a placeholder. Vale replaces it with the exact text it found, so each alert names the word that triggered it, such as "Remove the filler word 'Basically'."

Run Vale again. Three new `Custom.Filler` alerts appear, and the summary changes to 2 errors, 9 warnings, and 15 suggestions.

![Vale output showing the Custom.Filler alerts](images/ValeGithub/valeconfig8.png)

### Rule 3: Suggest a Replacement

The first two rules flag a word and leave the fix to the writer. A substitution rule flags a word and tells the writer which word to use instead. Create `styles\Custom\Terms.yml`:

```yaml
extends: substitution
message: "Use '%s' instead of '%s'."
level: error
ignorecase: true
swap:
  utilize: use
  utilized: used
  utilizes: uses
  utilizing: using
```

Two things are new:

- `swap` is a list of `wrong: right` pairs. The left side is what Vale looks for, and the right side is the word to use instead.
- The message has two `%s` placeholders. The first is replaced by the word to use, and the second by the word Vale flagged.

Run Vale again. Line 5 now shows the new alert, and the summary changes to 3 errors, 9 warnings, and 15 suggestions.

![Vale output showing the Custom.Terms error on line 5](images/ValeGithub/valeconfig9.png)

Line 5 now has alerts from both Microsoft and Custom rules, and each one flags a different problem.

### Turn Off a Rule

Two alerts in the output come from `Microsoft.Vocab`. They ask you to check "Set a" and "alert" against a word list, and neither is a real problem in this guide. Every style package has rules that are useful in general but wrong for your content, and you can turn them off in `.vale.ini`.

Add one line to the `[*.md]` section:

```ini
StylesPath = styles
MinAlertLevel = suggestion
Packages = Microsoft

[*.md]
BasedOnStyles = Microsoft, Custom
Microsoft.Vocab = NO
```

The format is `Style.Rule = NO`. This turns off one rule and keeps the rest of the Microsoft style. You edit your own configuration, so a later `vale sync` doesn't undo the change.

You can also change a rule's severity instead of turning it off. For example, `Microsoft.Passive = warning` makes passive voice more prominent.

Run Vale again. The two `Microsoft.Vocab` alerts are gone, and the summary shows 3 errors, 9 warnings, and 13 suggestions.

![Vale output after turning off Microsoft.Vocab](images/ValeGithub/valeconfig10.png)

## Prepare the Repository for GitHub

### Add a .gitignore File

When your workflow runs on GitHub, it starts from an empty machine. The workflow installs Vale and downloads the packages listed in your `.vale.ini`. Anything else that you have created for Vale, such as your custom rules, has to come from your repository. For this project:

- The Microsoft style comes from a package, so the workflow downloads it with `vale sync`. You don't need to commit it.
- Your custom style exists only on your computer. No package contains it, so you must commit it.

Create `.gitignore` in the project root with this single line:

```text
styles/Microsoft/
```
A `.gitignore` file lists the files and folders that Git skips when you commit.

This line skips only the Microsoft folder. If it listed the whole `styles` folder, Git would skip your custom rules too.

### Create the Workflow

Create `.github\workflows\vale.yml` with this content:

```yaml
name: Vale

on: [pull_request]

permissions:
  contents: read
  pull-requests: write

jobs:
  vale:
    name: Prose lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: vale-cli/vale-action@v3
        with:
          files: docs
          reporter: github-pr-review
          fail_on_error: true
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

Here is what the workflow does:

| Setting | What it does |
|---|---|
| `on: [pull_request]` | Runs the workflow when you open a pull request and each time you push new commits to it. |
| `contents: read` | Lets the workflow read your repository files. |
| `pull-requests: write` | Lets the workflow add comments to pull requests. Vale uses this to post each alert, such as replacing 'e.g.' with 'for example'. |
| `actions/checkout` | Makes your repository files available to the workflow. |
| `vale-cli/vale-action@v3` | The official Vale action. It installs Vale, runs `vale sync`, and checks your files for style issues. |
| `files: docs` | Checks only the `docs` folder. |
| `reporter: github-pr-review` | Posts each Vale alert as a comment on the pull request. |
| `fail_on_error: true` | Marks the check as failed when there is at least one error-level alert. |

### Create the GitHub Repository

1. Sign in to GitHub and select **New repository**.
2. Enter a name, such as `vale-docs-demo`.
3. Choose **Public**.
4. Leave Add README, .gitignore, and license unchecked. Your local folder already has content, and an empty repository avoids conflicts on the first push.

    ![New repository on GitHub](images/ValeGithub/valeconfig11.png)

5. Select **Create repository**.

### Push the Setup to the Main Branch

Push the workflow to `main` first. In the next section, you create a branch from `main` and add your guide to it. When you open a pull request to merge the guide into `main`, GitHub runs the workflow.

Add the setup files by name. This leaves `docs` out on purpose, because you push the sample guide on a branch later.

```cmd
git add .gitignore .vale.ini styles/Custom .github
git status
```

The status output should list these files as staged:

```text
Changes to be committed:
        new file:   .github/workflows/vale.yml
        new file:   .gitignore
        new file:   .vale.ini
        new file:   styles/Custom/Filler.yml
        new file:   styles/Custom/Please.yml
        new file:   styles/Custom/Terms.yml

Untracked files:
        docs/
```

Check that all three files in `styles/Custom/` are listed, that `docs/` is still untracked, and that nothing from `styles/Microsoft/` appears. Then commit and push. Replace `<your-username>` with your GitHub username.

```cmd
git commit -m "Add Vale config, custom rules, and workflow"
git branch -M main
git remote add origin https://github.com/<your-username>/vale-docs-demo.git
git push -u origin main
```

Refresh your repository page. You see `.github/workflows`, `styles/Custom`, `.gitignore`, and `.vale.ini`, and you don't see a `docs` folder or `styles/Microsoft`.

![The GitHub repository after the first push](images/ValeGithub/valeconfig13.png)

## Run Vale in a Pull Request

### Push the Guide to a Branch

In a team, you rarely push straight to `main`. Instead, you push your changes to a separate branch and open a pull request, so teammates and automated checks can review them before they reach `main`. This tutorial follows the same pattern.

Make sure `docs\inventory-guide.md` is still the original, unfixed draft. Then create a branch, commit the file, and push the branch:

```cmd
git checkout -b add-inventory-guide
git add docs/inventory-guide.md
git commit -m "Add inventory guide"
git push -u origin add-inventory-guide
```

`git checkout -b` creates a new branch and switches to it. `git push -u` links your local branch to a branch with the same name on GitHub, so later pushes need only `git push`.

Nothing runs yet, because the workflow starts on pull requests, not on pushes.

### Open the Pull Request

1. Go to your repository on GitHub and select **Compare & pull request**. If you don't see it, open the **Pull requests** tab and select **New pull request**.

    ![Pull request button on GitHub](images/ValeGithub/valeconfig15.png)

2. Check that the base branch is `main` and the compare branch is `add-inventory-guide`.

    ![Pull request page showing base main and compare add-inventory-guide](images/ValeGithub/valeconfig16.png)

3. Select **Create pull request**.
4. Scroll to the checks section at the bottom of the page. After about a minute, **Vale / Prose lint** changes from a yellow dot to a red X.

    ![The pull request showing the failed Vale check](images/ValeGithub/valeconfig17a.png)

The check failed because the guide has three error-level alerts.

Open the **Files changed** tab. Vale posts each alert as a comment on the line that caused it. The icons show the severity: a red circle with a slash for an error, a warning sign for a warning, and a memo for a suggestion.

![Inline Vale comment showing an error](images/ValeGithub/valeconfig17error2.png)

![Inline Vale comment showing a warning](images/ValeGithub/valeconfig17warning.png)

![Inline Vale comment showing a suggestion on line 7](images/ValeGithub/valeconfig17suggestion.png)

The comments match the alerts you saw when you ran Vale on your computer. GitHub shows alerts from your `Custom` rules together with the Microsoft ones.

### Fix the Draft and Push Again

Edit `docs\inventory-guide.md` on your computer. Work through the alerts in Vale's output, or in the comments on your pull request. Each alert names the rule and tells you what to change. Here are two examples from the sample guide.

| Example 1 | |
|---|---|
| **Before** | This guide is utilized to help you manage stock in ExampleInventoryProduct. |
| **Alerts** | `Custom.Terms`, `Microsoft.Passive` |
| **After** | Use this guide to manage stock in ExampleInventoryProduct. |

| Example 2 | |
|---|---|
| **Before** | In order to add a new product, Click on the Products menu. |
| **Alerts** | `Microsoft.Wordiness`, `Microsoft.UIVerbs` |
| **After** | To add a new product, select the Products menu. |

Fix the remaining alerts the same way, and then run Vale again until you see 0 errors, 0 warnings, and 0 suggestions:

```cmd
vale docs\inventory-guide.md
```

![Vale output showing zero errors, warnings, and suggestions](images/ValeGithub/valeconfig18fixedissueslocal.png)

Then commit and push to the same branch:

```cmd
git add docs/inventory-guide.md
git commit -m "Fix style issues in inventory guide"
git push
```

You don't open a new pull request. A pull request always shows the current state of its branch, so the push updates it and starts the workflow again. After a short wait, the check turns green:

![The pull request showing that all checks have passed](images/ValeGithub/valeconfig19fixedissuesgit.png)

The **Conversation** tab now shows 0 comments, so Vale has no alerts left.

![The pull request with no comments](images/ValeGithub/valeconfig19fixedissuesgitconv.png)

### Merge and Sync

1. On the pull request page, select **Merge pull request**, and then **Confirm merge**.
2. Select **Delete branch** to keep the repository tidy. This is optional. The merged work stays in `main`, and the pull request keeps the full history.

![The merged pull request](images/ValeGithub/valeconfig20meergedone.png)

The merge happened on GitHub, so your local copy of `main` doesn't have it yet. Bring it up to date:

```cmd
git checkout main
git pull
git branch -d add-inventory-guide
```

- `git checkout main` switches from your branch back to `main`.
- `git pull` downloads the merged changes into `main`, so your local `docs\inventory-guide.md` is the fixed version.
- `git branch -d add-inventory-guide` deletes your local copy of the branch.

![Updating local copy after merge](images/ValeGithub/valeconfig23.png)

Your GitHub repository now runs Vale on the `docs` folder whenever you open or update a pull request.

??? info "How I developed this tutorial"

    AI helped me with this tutorial. I used it to create a sample user guide with deliberate style problems, to edit my writing for clarity, and for technical help such as setting up the GitHub Actions workflow. I planned the structure of the tutorial, ran every step on my own computer, took the screenshots, and documented the results as I saw them.