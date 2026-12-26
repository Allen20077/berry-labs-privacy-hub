<<<<<<< HEAD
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
=======
# Berry Labs

### Independent Software, AI & Product Development

**One hub for projects, product information, privacy documentation and support.**

[Website](https://allen20077.github.io/berry-labs-privacy-hub/) · [Projects](https://allen20077.github.io/berry-labs-privacy-hub/#projects) · [Privacy Policies](https://allen20077.github.io/berry-labs-privacy-hub/#policies) · [Support](https://allen20077.github.io/berry-labs-privacy-hub/support.html)

---

## About Berry Labs

Berry Labs is an independent technology and development hub showcasing software, applications, browser extensions, AI tools and experimental projects.

This repository serves as the central information website for Berry Labs. It brings project information, privacy policies, website terms and support resources together in one place.

## What We Do

- **Software Development:** Building applications and digital products.
- **Artificial Intelligence:** Exploring AI tools, intelligent systems and automation.
- **Browser Extensions:** Developing tools that improve everyday browsing and productivity.
- **Experimental Projects:** Researching, testing and developing new technology ideas.
- **Product Documentation:** Maintaining project information, privacy policies and support resources.

## Website Sections

| Section | Purpose |
|---|---|
| Projects | Explore projects developed under Berry Labs |
| Privacy Policies | Review individual product privacy practices |
| Terms | Read website terms |
| Support | Find assistance and contact information |

## Project Directory

Projects are added to the website as they are developed and released.

Each project has its own information page and privacy policy where applicable.

## Repository Structure

```text
berry-labs-privacy-hub/
│
├── index.html
├── styles.css
├── README.md
├── terms.html
├── support.html
│
└── policies/
    ├── berry-netflow.html
    └── project-policy-template.html
```

## Run Locally

This is a static website built using HTML and CSS.

1. Clone the repository:

   ```bash
   git clone https://github.com/Allen20077/berry-labs-privacy-hub.git
   ```

2. Open the project folder.
3. Open `index.html` in your browser.

No Node.js installation or build process is required.

## Deployment

The website is hosted using GitHub Pages.

**Live Website:**  
https://allen20077.github.io/berry-labs-privacy-hub/

To configure deployment:

1. Open repository Settings.
2. Select Pages.
3. Choose Deploy from a branch.
4. Select `main`.
5. Select `/(root)`.
6. Save and wait for deployment.

## Privacy & Transparency

Berry Labs aims to provide clear, project-specific information about data handling.

Privacy policies should accurately explain:

- Information collected or processed.
- Why information is used.
- Where information is stored.
- Third-party services and integrations.
- Data retention and deletion practices.
- Available privacy choices and contact information.

Each project must have its own accurate privacy policy. The same policy must not be reused across projects with different data practices.

## Adding New Projects

To add another project:

1. Create a copy of `policies/project-policy-template.html`.
2. Rename it using the new project name.
3. Update the policy with the project's actual data practices.
4. Add the project card to `index.html`.
5. Link the project to its respective privacy policy.
6. Test all links before publishing.

## Technology

- HTML5
- CSS3
- Git
- GitHub Pages

## Contact & Support

For project-related questions, technical support or privacy enquiries, visit:

**Support:**  
https://allen20077.github.io/berry-labs-privacy-hub/support.html

---

<div align="center">

### BERRY LABS

**Build. Experiment. Improve.**

*An independent technology and development hub.*

</div>
>>>>>>> 9bfc7d336b9c20e3ab02d1194af1e6e2787753a4
