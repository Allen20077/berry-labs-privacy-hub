# Berry Labs Privacy & Project Hub

A responsive static website for a central project directory, product-specific privacy policies, website terms and support.

## Run locally
Open `index.html` in Chrome. No build tools or server are required for this static version. You can also open the folder in VS Code and use Live Server.

## Before publishing
1. Replace `[ADD YOUR SUPPORT EMAIL]` everywhere with an email address you monitor.
2. Review `policies/berry-netflow.html` against the complete released extension and all data flows. The policy is a draft based on the implementation details currently described, not a verified legal assessment.
3. Add a separate policy for each project using `policies/project-policy-template.html`.
4. Update the project cards and policy links in `index.html`.
5. Add the real operator/legal identity and jurisdiction-specific details where required.
6. Test all pages and links after deploying to HTTPS.

## Important
Use the same site design and reusable policy structure across projects, not one identical privacy policy. Different apps may collect different data, use different vendors, retain data for different periods or have different legal requirements. Each policy must accurately describe its own product. Seek qualified legal review before relying on it for legal compliance.

## Suggested free static hosting
GitHub Pages or another static HTTPS host can serve these files. Upload the contents of this folder to the repository root and preserve the `policies/` directory.
