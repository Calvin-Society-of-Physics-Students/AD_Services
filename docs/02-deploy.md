# Put the back end online

Every merge to `main` runs the tests, then updates the live API.

## 1. Create the free app

1. Sign up for [Azure for Students](https://azure.microsoft.com/en-us/free/students) with your Calvin email, if you have not already.
2. In the [Azure portal](https://portal.azure.com), search **App Services**, then select **Create → Web App**.
3. Use these settings:

| Setting | Value |
| --- | --- |
| Resource group | `drone-project` |
| Name | `ad-services`, plus something unique |
| Publish | Code |
| Runtime | Java 21, with Java SE as the web server |
| Operating system | Linux |
| Pricing plan | **Free F1**. Check this, because the default can cost money |

If Azure reports a quota or region error, try another region.

## 2. Add the settings

In the app, open **Settings → Environment variables** and add:

| Name | Value |
| --- | --- |
| `MONGODB_URI` | Your Atlas connection string |
| `CORS_ORIGINS` | Your front end URL, with no `/` at the end. Use `http://localhost:3000` until you have it |

For the phone app, add `,capacitor://localhost,https://localhost` to the end of `CORS_ORIGINS`.

## 3. Let GitHub deploy

1. In the app, open **Settings → Configuration** and turn on **SCM Basic Auth Publishing**.
2. On the **Overview** page, select **Download publish profile**.
3. In the AD_Services repo on GitHub, open **Settings → Secrets and variables → Actions**.
4. Add a secret called `AZURE_PUBLISH_PROFILE`. Paste in the whole file, then delete the file.
5. Add a variable called `AZURE_APP_NAME` with your app's name.

This is the quickest method. Microsoft recommends OpenID Connect, which stores no password, so switch to it later.

**File: `.github/workflows/ci.yml`**

```yaml
name: CI and deploy

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21
          cache: maven
      - run: ./mvnw -B verify
      - name: Deploy (main only)
        if: github.event_name == 'push'
        uses: azure/webapps-deploy@v3
        with:
          app-name: ${{ vars.AZURE_APP_NAME }}
          publish-profile: ${{ secrets.AZURE_PUBLISH_PROFILE }}
          package: target/*.jar
```

## 4. Ship it

```bash
git status
git add .
git commit -m "Add buildings API, tests, and deployment"
git push -u origin feature/api
gh pr create --fill
gh pr checks --watch
```

Before you commit, make sure no file contains your database password. This repo is public.

Read the changes on GitHub, then merge the pull request.

**Check:** open `/api/buildings` on your Azure URL. Copy the URL from the app's **Overview** page. The first load can take a minute or more.

Now follow the front end's `docs/02-deploy.md`.

## Free limits

- **App:** [F1 gives 60 CPU minutes a day](https://azure.microsoft.com/en-us/pricing/details/app-service/linux/) and 1 GB of memory. It sleeps when unused. Open the site a few minutes before showing it to anyone.
- **Database:** [the free cluster holds 0.5 GB](https://www.mongodb.com/docs/atlas/reference/free-shared-limitations/) and pauses after 30 days without use.

## Read the logs

In the Azure app, open **Log stream**. Look here first when something breaks.

The job description mentions CloudWatch, which is the AWS tool for this. On Azure, the matching tools are Log stream and Application Insights. The skill is the same: find the error, note the time, and match it to a request. Be ready to say you used the Azure version.

## Practise debugging

1. Put a wrong password in `MONGODB_URI` on Azure. What does the website show, and what do the logs show?
2. Ask for a building that does not exist. Why is that a 404 and not a 500?
3. Set `CORS_ORIGINS` to the wrong site. Why does the API work in a browser tab but not from the website?

Put the correct values back when you finish.
