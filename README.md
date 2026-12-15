# Sunservice

Static website package for deployment on Render.

## Deploy
1. Extract this ZIP archive.
2. Upload the extracted files (`index.html`, `render.yaml`, and this README) to the root of a GitHub repository.
3. In Render, create a new Blueprint and connect that GitHub repository, or create a Static Site using the repository with the publish directory set to `.`.

The site uses the Supabase project URL and publishable browser key already configured in `index.html`. Never add a Supabase service-role/secret key to this repository.
