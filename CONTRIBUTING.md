# Contributing to Volt AI Chatbot

Thank you for taking the time to improve Volt AI Chatbot. Thoughtful bug reports, usability feedback, documentation fixes and focused pull requests are welcome.

## What is included in this repository?

This public repository contains the website, demo widget, example configuration and tests. The production backend is private and is not part of this repository. Contributions must not depend on access to that private backend.

## Before opening an issue

1. Check whether the issue has already been reported.
2. Use the Bug report or Feature request template.
3. Include the browser, device, language and steps needed to reproduce the behaviour.
4. Remove personal data and never include passwords, API keys, tokens, customer records or private contact details.

## Before submitting a pull request

1. Keep the change focused and explain the problem it solves.
2. Avoid adding dependencies unless they are necessary.
3. Preserve the existing multilingual behaviour and accessible, mobile-friendly UI.
4. Run the automated tests:

   ```bash
   node run-tests.js
   ```

5. For browser-facing changes, also serve the project over HTTP and check `tests.html` in a browser.
6. Describe the tests you ran and include screenshots for visible UI changes.

## Pull request expectations

- Explain what changed and why.
- Link the related issue where applicable.
- Do not commit credentials, private backend code, production data or generated secrets.
- Be respectful and constructive when discussing feedback.

By submitting a contribution, you confirm that you have the right to share the submitted work. No contribution is guaranteed to be accepted.
