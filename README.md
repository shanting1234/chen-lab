# Chen Lab — GitHub Pages
Version 1: independently hosted, static responsive academic website. All site content is in index.html; styling is in style.css; real photographs from the existing public UF Chen Lab website are in assets/.

## Preview
Open index.html from the extracted folder, or run python3 -m http.server 8000 in this folder and visit http://localhost:8000.

## Deploy on GitHub Pages
1. Create a repository called chen-lab (public for the free GitHub plan).
2. Upload the contents of this folder (not the outer folder) to the repository's main branch: index.html, style.css, assets/, .nojekyll, README.md.
3. Open Settings > Pages > Build and deployment. Choose Deploy from a branch, main, / (root), then Save.
4. The resulting address will normally be https://YOUR-USERNAME.github.io/chen-lab/. It may take several minutes to finish deployment.
5. Future changes to the selected branch are deployed automatically. Review pull requests before merging.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Editorial review before public launch
- Confirm the proposed mission and three research themes, particularly how much about the emerging AI direction should be public.
- Confirm current recruiting status directly with PI; this version intentionally links to the existing recruiting instructions without stating a conflicting status.
- Verify the people roster, names, image permissions, and any student consent before reposting photos on a new hosting provider.
- Confirm all project statuses. Complete publications list, CV, lab news, and undergraduate and alumni roster after obtaining approved materials. The existing official UF pages and Google Scholar are linked in the interim.
- Original source: https://chenlab.psych.ufl.edu/ and faculty profile https://people.clas.ufl.edu/chenshanting/.
- The hero, PI and member photographs are copied from the existing lab website for review. Do not distribute them publicly until permissions are confirmed.
- Public papers linked by DOI: 10.1177/21677026251409754, 10.1016/j.ssmph.2025.101810.
- No analytics, forms, credentials, unpublished data, grant proposals, or private documents are included.

## Maintenance
Edit index.html for news, people, projects, and publications. Add approved photos to assets/ and update image paths and alt text; edit CSS only for visual styling. All links use relative paths for GitHub Pages compatibility. The website does not depend on a backend, framework or paid build service.
