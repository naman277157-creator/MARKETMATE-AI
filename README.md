# MarketMate AI

MarketMate helps a small business turn a product into a promotion, prepare content and a UGC-style video ad, record the results, and pick an experiment for the next campaign.

## Try the demo

Open https://marketmate-ai-261207.web.app. The demo opens with sample bakery data. It supports the campaign, offer, content and analytics walkthrough without a cloud account. The optional sample ad was assembled from the demo photo. Live Gemini generation requires the signed-in cloud workspace.

1. Review the profile and its product price floor.
2. Create a campaign or open **Weekend Brownie Drop**. Review the captions, audience hypotheses and schedule.
3. Open **Video studio**. Load the sample in demo mode, or sign in and use the business’s product photo with Gemini Omni 1.2 Flash.
4. In **Analytics**, enter totals for views, link clicks, attributed orders and attributed revenue. Save to see a recommended experiment.
5. Use **About MarketMate** for the target customer, revenue model, expansion plan and competitor comparison.

## Stack and deployment

React, Vite, and Firebase Hosting serve the UI. Node.js and Express run on second-generation Cloud Functions. Firebase Auth supports email/password and phone verification. Firestore Enterprise Native mode and Cloud Storage hold private records and media. Gemini Flash plans campaigns. Gemini Omni 1.2 Flash produces 9:16 footage, and FFmpeg adds the verified name, price and CTA to the final shot.

A Firebase web app registration supplies the public frontend configuration. Copy the values from the Firebase CLI into an ignored .env.local file using .env.example as the format.

    npx -y firebase-tools@latest apps:list WEB --project marketmate-ai-261207
    npx -y firebase-tools@latest apps:sdkconfig WEB APP_ID --project marketmate-ai-261207

The production project must have an active billing link. From PowerShell, run the provisioner as a project owner signed in to Firebase and gcloud.

    npm ci
    npm --prefix functions ci
    ./scripts/provision-cloud.ps1 -Project marketmate-ai-261207 -Account PROJECT_OWNER_EMAIL

The provisioner enables APIs, grants the runtime service account access to Firestore and the model, attaches the Firebase Storage bucket, enables email and SMS providers, and deploys the app. Pass -UseExistingRuntime when the runtime service account and its project roles have already been provisioned. Phone SMS is configured for India and the United States. Set the SmsRegions argument when deploying to another intended market. Verification from a real phone is a separate smoke test.

## Local development

    npm ci
    npm --prefix functions ci
    npm run dev
    npm test

With Google Chrome installed, use npm run test:browser to check phone sign-in retries on the hosted app. Set MARKETMATE_TEST_URL to test a hosted preview. The browser test simulates the SMS service and reCAPTCHA so it can exercise failed sends without delivering a text.

To exercise the local authenticated API, start the Firebase emulator suite in a separate terminal and run the API smoke test.

    npx -y firebase-tools@latest emulators:start --only auth,functions,firestore,storage --project demo-marketmate
    node scripts/smoke-emulator.mjs

For the browser to use the emulated account, set VITE_FIREBASE_PROJECT_ID to demo-marketmate and VITE_AUTH_EMULATOR_URL to http://127.0.0.1:9099 before starting Vite. Gemini generation is a cloud call. The public demo uses local templates and sample assets.

The client accesses Firestore and Storage through the authenticated API. Direct client access is denied by both rulesets. Campaign plans and analytics are scoped to the verified Firebase UID. The video endpoint is limited to three submissions per account per UTC day.

The sample product photo is from [Unsplash](https://images.unsplash.com/photo-1606313564200-e75d5e30476c).
