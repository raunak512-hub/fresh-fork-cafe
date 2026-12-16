THE FRESH FORK CAFE — WEBSITE + ADMIN PANEL STARTER

What is included:
- Updated website that reads its menu and prices from content/menu.json.
- Admin editor at /admin/ for editing menu names, descriptions, prices and uploading photos.
- Uploads go into assets/uploads and are published with the menu.
- Initial prices set as requested: Plain Maggi ₹49, Veg Maggi ₹59, French Fries ₹59.
- Sandwich and French Fries have photo upload fields; Bread Pizza already has its own photo field.
- Other menu prices retained from the supplied website.

IMPORTANT: The admin editor is prepared, but cannot log in/publish until it is connected to your GitHub repository and an OAuth provider.
In admin/config.yml replace:
  YOUR_GITHUB_USERNAME/YOUR_REPOSITORY_NAME
  YOUR_OAUTH_PROVIDER_URL
with the actual values from your GitHub/OAuth setup.
Do not publish this admin configuration with placeholders and expect login to work.

Typical setup:
1. Create a GitHub repository and upload the CONTENTS of this folder.
2. Connect that repository to your existing Netlify site (Site configuration > Build & deploy > Continuous deployment).
3. Configure a GitHub OAuth provider for Decap CMS and set its callback URL to:
   https://YOUR-SITE.netlify.app/admin/
   (The exact OAuth provider URL and callback depend on the provider you choose.)
4. Put the repository and OAuth values into admin/config.yml.
5. Deploy. Open https://YOUR-SITE.netlify.app/admin/ and sign in.
6. Edit menu items, upload images, then Publish. Netlify rebuilds/deploys the live site from the repository.

If the existing Netlify site is currently deployed by drag-and-drop and has no linked Git repository,
link the new GitHub repository to that same Netlify site before expecting the editor to publish changes.
The website URL itself is not changed by this package.

For any uploaded food photo, use the "Food Photo" field on the relevant item:
- Bread Pizza
- Sandwich
- French Fries

This package does not create or know your GitHub account, repository name, OAuth secret, or Netlify permissions.
