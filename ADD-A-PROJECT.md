# Add another project to Berry Labs

Use the same **visual design and page structure**, but create a separate privacy policy for each product. Do not copy Berry NetFlow's data claims into another project's policy unless they are true for that project.

## 1. Create its policy page
1. Copy `policies/project-policy-template.html`.
2. Rename the copy, for example `policies/rounvia.html`.
3. Replace every `[BRACKETED PLACEHOLDER]`.
4. Document the actual data collected, purpose, storage, backend, third-party providers, retention, deletion and contact details.
5. Remove sections that genuinely do not apply; add sections required by the product and applicable law.
6. Verify every claim against the complete code, SDKs, infrastructure and provider configuration.

## 2. Add a project card to `index.html`
Find the `<!-- PROJECT CARDS -->` area (the project directory section). Copy the Berry NetFlow `<article class="project-card">...</article>` and change:
- Project name
- One-line description
- Product type tag
- Policy link, e.g. `policies/rounvia.html`

## 3. Add its policy link
In the privacy/legal grid, duplicate a `.legal-card` and update its title, description and `href`.

## 4. Publish
Upload the full folder contents to your static hosting provider. Keep the `policies/` folder and relative links intact. Test every page on the published HTTPS domain.

## Checklist before release
- [ ] Correct project name and operator identity
- [ ] Real, monitored support email
- [ ] All data categories and purposes match the implementation
- [ ] Every backend, SDK, AI provider, analytics tool and external API is disclosed where relevant
- [ ] Storage location, retention and deletion are accurate
- [ ] User rights/contact process is accurate for target jurisdictions
- [ ] No bracketed placeholders remain
- [ ] Links work on the live HTTPS site
- [ ] Chrome Web Store privacy disclosures match the policy and actual extension behavior
