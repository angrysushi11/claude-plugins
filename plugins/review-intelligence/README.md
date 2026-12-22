# App Review Intel

![App Review Intel logo](assets/logo.svg)

Bring a handful of app reviews and decide what to fix, test or say first. Each finding shows the reviews behind it, how often the issue appeared and what still needs checking.

## What changed in 0.4.0

This edition analyzes the review text you provide in the conversation. It removes live store retrieval and the remote connector. If you previously supplied a store link, paste a few reviews or copy the relevant rows from an export instead. A link by itself cannot supply review evidence. No account connection is required.

## Try it

In Claude, type `/app-review-growth-analyzer` and select the entry labeled **App Review Intel**. If an older review connector is also installed, this shortcut selects the analysis skill. Paste your reviews and ask a question.

Paste only material you have permission to share. Remove names, emails, order numbers and other identifying details. Add an app or market label if you want to compare groups.

- “Are people unhappy with the price or when they have to pay? R1 I had to subscribe before lesson one. R2 I wanted a trial first. R3 I like the lessons but $18 is too expensive.”
- “Which part of onboarding should we test first? A I couldn’t find import. B Import works but I lost my place. C I only found import after asking support.”
- “Here are two batches of customer reviews from different releases. Which complaints recur, and what should we check before calling this an improvement?”

In the first example, two of three reviews mention paying before trying the product. One mentions the price. Test showing a first lesson before the paywall. The sample cannot establish whether that change would improve paid conversion.

## How it works

The analysis starts with the decision you need to make. It keeps stable review IDs, separates samples, reports duplicates and gaps, and distinguishes observations from hypotheses. Ask for customer language, a comparison, a focused test or the full report. To compare a later release, bring both batches with matching dates, markets and filters where possible.

## Privacy and support

This plugin contains instructions and examples. It has no remote server connection, local executables, analytics or independent storage. Claude handles the conversation under your account settings. This plugin does not retrieve, transmit or store your reviews outside that conversation.

[Privacy policy](https://www.willthiseverwork.com/plugins/privacy/) · [Support](https://www.willthiseverwork.com/plugins/privacy/#support)

## License

Apache License 2.0. See [LICENSE](LICENSE).
