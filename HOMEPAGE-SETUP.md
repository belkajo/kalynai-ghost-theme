# Kalyn AI content setup

These steps are for the site owner to perform in Ghost Admin after reviewing and installing this theme. No existing content is changed by the theme installation.

## Homepage

The theme's `home.hbs` looks up a **published, public page with the slug `home`**. It does not use the page as a route, so no `routes.yaml` change is needed if `/` already uses Ghost's normal homepage. If you use custom routing for `/`, ensure that route renders `home.hbs` or restore the default homepage route. Inspect the existing routes before making any changes.

1. In **Pages**, check whether a page with the URL slug `home` already exists. Do not replace an existing page without reviewing it. If it is suitable, edit it; otherwise resolve the slug conflict before creating a page. Changes to a published page become public when updated.
2. Create a page and set its URL slug to `home` in page settings. Its **title** becomes the large hero heading. Set the **custom excerpt** in page settings to the short introduction below it. An empty excerpt is omitted.
3. In the page editor, add the longer homepage copy: for example, a Heading 2 “What I do”, its paragraphs, a Heading 2 “Kalyn Shopping Assistant”, and its introduction. Links and images can be added using the editor. Publish the page when ready; drafts and private/member-only pages are not available to the public homepage query. The page also remains accessible at `/home/` under default routing.
4. In **Settings → Site → Design & branding → Customize → Theme → Homepage**, set **Homepage call to action text** and **Homepage call to action URL**. The defaults are “Get in touch” and `/contact/`. Use a root-relative path such as `/contact/` or a full `https://` URL. If either setting is empty, the link is omitted. Use a full URL if Ghost is installed in a subdirectory.
5. Check the homepage after publishing. If no matching public page exists, the theme displays the publication title and graphic, without the editorial copy or call to action. Keep the existing live theme active until the page and settings are ready if that fallback is not acceptable.

The editor supplies the heading, introduction and body; the theme owns the layout and connected-circles graphic. The separate CTA settings keep the link in the hero without imposing a particular editor-card structure. The `/home/` page is an extra public URL; custom routing could hide or redirect it, but is not required here and should be planned separately.

## About and Contact

In **Pages**, open **About**, edit its Ghost-managed content, and update it when ready. Its current subscription text is content, not part of this theme; installing the theme does not replace it. Edit **Contact** the same way. The page setting to show or hide the title and feature image remains respected. Navigation links are managed in **Settings → Site → Navigation**.
