# VSG (Vibe Security Gate)

VSG helps people who build apps with AI coding tools find and fix security problems before they launch.

## Who it is for

You build web apps, SaaS products or websites with an AI coding assistant, and you are not a security specialist. VSG looks for the problems a professional would check first, for example:

- private keys that visitors can see
- database tables that anyone can read or change
- payment webhooks that anyone can fake
- server code that never checks who is asking

Each finding is explained in plain language, with a fix you can paste into your coding assistant and a way to confirm it worked.

## What the result means

- **PASS**: the checks that ran found nothing that must be fixed. This is not a promise that your app is secure, and the report lists what was not checked.
- **BLOCKED**: there is at least one problem to fix before you launch.
- **INCOMPLETE**: a required check could not run or could not look at everything. Treat this as not passed.

## Try it

VSG is an early (alpha) version. It is on npm under the tag `next`, so include `@next` in the command. You need Node.js 22.13 or newer. Run this in your app's folder:

```
npx @m2-ai/vsg@next scan
```

To try it first on a sample app that is insecure on purpose:

```
git clone https://github.com/m2-ai-labs/vsg
cd vsg
npm ci
node scripts/demo.mjs
```

The code and the full guide are in the [vsg repository](https://github.com/m2-ai-labs/vsg).

## Report a security problem

If you find a security problem in VSG itself, please do not open a public issue. In the `vsg` repository, open the **Security** tab and choose **Report a vulnerability**. Only the maintainers can see the report.

For a wrong or missed result (not a vulnerability in VSG), open an issue. Never paste a real key or password into an issue.

VSG is made by M2 AI, LLC. The engine is open source under Apache-2.0.
