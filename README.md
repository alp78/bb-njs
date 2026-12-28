# bb-njs

An example of continuous deployment: a small Express application that Bitbucket Pipelines deploys to Google App Engine at each push.

## Files

- `app.js`: the application, which answers `/` with one sentence
- `app.yml`: App Engine configuration
- `bitbucket-pipelines.yml`: deployment steps

## Deployment steps

1. Install the Google Cloud SDK, in a fixed version.
2. Sign in with a service account.
3. Install the packages with npm.
4. Deploy a new version, without sending it any traffic.

The pipeline reads the service account key from the variable `GOOGLE_CLIENT_SECRET`, set in the Bitbucket repository. The key never appears in the code.

## Local run

```bash
npm install
npm start
```

The application answers on <http://localhost:8080>.

The files date from 2018 and target Node.js 8, which has reached its end of life. For a new deployment, update the version in `app.yml`, `package.json` and `bitbucket-pipelines.yml`.
