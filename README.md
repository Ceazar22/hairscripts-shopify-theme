# Shopify Theme Local Workspace

This folder is for a local, Git-tracked copy of a Shopify theme from:

`https://admin.shopify.com/store/hairscripts-fo`

The safe workflow is:

1. Pull a remote theme into this folder.
2. Commit the downloaded files.
3. Edit locally.
4. Commit your edits.
5. Only push to Shopify when you intentionally decide to publish or update a remote theme.

## Pull A Theme

List available themes:

```bash
shopify theme list --store hairscripts-fo
```

Pull the selected theme by ID or name:

```bash
shopify theme pull --store hairscripts-fo --theme THEME_ID_OR_NAME
```

For the live theme specifically:

```bash
shopify theme pull --store hairscripts-fo --live
```

## Local Git Workflow

After the first pull:

```bash
git add .
git commit -m "Pull Shopify theme"
```

Before pulling updates from Shopify later, commit or stash local work first:

```bash
git status
git add .
git commit -m "Describe local changes"
shopify theme pull --store hairscripts-fo --theme THEME_ID_OR_NAME
```

## Avoid Touching Shopify Themes

The commands above only read/download theme files. Avoid these until you are ready to modify Shopify:

```bash
shopify theme push
shopify theme publish
```
