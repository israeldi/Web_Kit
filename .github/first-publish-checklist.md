# First-publish checklist for a GitHub Pages portfolio

Use the [Quant Lab workshop](https://israeldi.github.io/quantlab/web_kit/) to create a site from [Web Kit](https://github.com/israeldi/Web_Kit/generate). Before sharing the site, work through the checks below.

## Choose the address

| Example repository | Public address | `url` in `_config.yml` | `baseurl` in `_config.yml` |
| --- | --- | --- | --- |
| `octocat.github.io` | `https://octocat.github.io/` | `"https://octocat.github.io"` | `""` |
| `portfolio` | `https://octocat.github.io/portfolio/` | `"https://octocat.github.io"` | `"/portfolio"` |

Use your own username and repository name. Set `repository` to your new GitHub repository. For project sites, use Jekyll's [`relative_url` filter](https://jekyllrb.com/docs/liquid/filters/) on internal links you add to templates so that they include the repository path.

## Replace the sample profile

- In [`_config.yml`](../_config.yml), update the site title, description, site author, and footer links. Replace the sample portrait and keep only the contact links you want displayed publicly.
- In [`_pages/about.md`](../_pages/about.md), replace the example biography, résumé URL, and contact fields with the material you want to share. This page is the template's homepage.
- In [`_data/navigation.yml`](../_data/navigation.yml), point the sample GitHub and LinkedIn menu entries to your profiles or remove them. Click through every menu item once the site is live.

## Open the site as a visitor

1. In your repository's **Settings → Pages**, choose **Deploy from a branch**, then select the branch containing your starter files and the root folder. Follow [GitHub's publishing-source steps](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
2. When the deploy succeeds, open **Visit site** in a private browser window. Check the visible name, introductory paragraph, and profile image. Open one project link and one résumé, contact, or profile link you intend readers to use.
3. If the page opens but a custom menu link or asset returns 404, compare its address with the published address above. On a project site, an address such as `/assets/example.png` needs the repository path when GitHub serves it; in a Jekyll template, `{{ "/assets/example.png" | relative_url }}` adds it.
4. Open the home page on a narrow screen and use the navigation again. After any fix, check the new Pages deployment and repeat the signed-out visit.

When these checks pass, share the Pages address with readers. The repository link is useful for anyone who needs the source or wants to reuse the starter.
