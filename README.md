# Find funding for your business: prototype

A prototype for trying out design changes to Find funding for your business. It uses the [GOV.UK Prototype Kit](https://prototype-kit.service.gov.uk/docs/).

This is not the live service, and its code should not be copied into the live service. Agreed designs are rebuilt in [business-finding-funding](https://github.com/govuk-business/business-finding-funding).

## Branches

Work on the `prototype` branch and push straight to it. No pull request or review is needed. Each push to `prototype` updates the website on Heroku.

The `main` branch only holds the starting point. The organisation's rules do not allow direct pushes to it.

## Run it on your computer

You need [Node.js](https://nodejs.org/) 26.

```sh
git clone https://github.com/govuk-business/bus-finding-funding-prototype.git
cd bus-finding-funding-prototype
git switch prototype
npm install
npm run dev
```

Then open http://localhost:3000.

## Where things are

| Path | What it holds |
| ---- | ------------- |
| `app/views/` | The pages. `app/views/index.html` is the home page |
| `app/views/layouts/main.html` | The layout every page uses |
| `app/routes.js` | Where each form goes next, including any branching |
| `app/data/session-data-defaults.js` | Example data that pages can use |
| `app/assets/sass/application.scss` | Extra styles |
| `app/config.json` | The service name and other settings |

## What not to include

- Passwords, keys or other secrets.
- Real names, email addresses or other personal details. Use made-up examples.

## Heroku

The website asks for a password before showing any page. The password is set in Heroku, under **Settings > Config Vars**, as `PASSWORD`. If it is not set, the website shows an error instead of the prototype.

Each push to the `prototype` branch runs the [Deploy workflow](.github/workflows/deploy.yml), which checks that the home page loads and then puts it on Heroku. If the check fails, the last working version stays on the website. The **Actions** tab on GitHub shows whether a deploy worked.

To set up a new Heroku app:

1. In Heroku, set `PASSWORD` under **Settings > Config Vars**.
2. In GitHub, under **Settings > Environments > heroku**, add an environment secret called `HEROKU_API_KEY`. The key is in Heroku under **Account settings > API Key**. Use a key from a Heroku account that can only reach this app, because anyone who can push to this repository could use it.
3. In GitHub, under **Settings > Secrets and variables > Actions > Variables**, add a **repository variable** called `HEROKU_APP_NAME` with the name of the app. An environment variable will not work. Until this is set, deploys are skipped.
4. In GitHub, under **Actions > Deploy**, select **Run workflow** and choose the `prototype` branch.

Do not connect the app to GitHub in Heroku. That would give Heroku access to every repository the person connecting it can reach.
