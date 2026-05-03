# website-frontend-theautoshop.net

Static website for [theautoshop.net](https://theautoshop.net).

## Deployment

The site is automatically deployed to GitHub Pages on every push to `main` via the workflow in `.github/workflows/deploy.yml`. It can also be triggered manually from the Actions tab using `workflow_dispatch`.

## Custom Domain

The `CNAME` file maps the site to `theautoshop.net`. DNS must have `A` records pointing to GitHub Pages:

- `185.199.108.153`
- `185.199.109.153`
- `185.199.110.153`
- `185.199.111.153`

## Project Structure

```
index.html                  # Main splash page
CNAME                       # Custom domain config
.github/workflows/deploy.yml # GitHub Pages deployment pipeline
```
