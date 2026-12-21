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

To connect a new Heroku app:

1. Set `PASSWORD` under **Settings > Config Vars**.
2. Under **Deploy**, choose **GitHub** and connect this repository.
3. Under **Automatic deploys**, choose the `prototype` branch and select **Enable Automatic Deploys**.
4. Select **Deploy Branch** once, to put the first version live.
