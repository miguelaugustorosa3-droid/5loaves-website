5Loaves Digital CMS starter

Included files:
- index.html: the one-page website, including the content loader
- content/site.json: editable website copy and SEO fields
- .pages.yml: Pages CMS configuration
- uploads/: destination for images uploaded through Pages CMS

Important:
- This starter edits the text in the existing page sections and existing list items. Adding or removing service cards, process steps, or other repeated elements requires a later code change.
- The contact form opens the visitor's email application. It is not connected to a form backend.
- The configured contact address is hello@weare5loaves.com. Make sure that mailbox exists before publishing it as the public contact address.

Deployment:
Upload the CONTENTS of this folder to the root of the 5loaves-website GitHub repository. Do not upload the enclosing folder itself.
Keep the Cloudflare Pages build command empty and set the output directory to the repository root (.).
