# ranty theme starter

A working blog for [ranty.dev](https://ranty.dev), with a plain theme meant to be
restyled. Use it as a starting point instead of guessing at the template contract.

## Use it

1. **Use this template** → create your repository (private is fine)
2. Connect it at [ranty.dev](https://ranty.dev)
3. Edit `ranty.yml`, replace the posts, restyle `theme/`

Publishing is `git push`.

## Layout

```
ranty.yml          your profile: name, bio, links, accent colour
posts/*.md         one file per post, YAML frontmatter on top
theme/
  index.liquid     the blog index
  post.liquid      a single post
  style.css        all styling (no <style> tags — they are stripped)
AGENTS.md          the full template contract
```

## Restyling with a coding agent

Point your agent at this repository and tell it to read **`AGENTS.md` first**. That file
lists every variable a template receives, the rules that are not obvious (your template
renders the page *body*, not the document; `<link>` and `<script>` are stripped; there is
no `{% include %}`), and the traps.

The trap worth knowing up front: **Liquid renders an unknown variable as an empty string**.
`{{ post.cover_image }}` when the field is `cover_url` produces no error — just a blank
space. After each sync, check *Settings → theme* on ranty.dev: unknown references are
reported there with the file and line.

## Custom themes are a Pro feature

Without an active subscription the theme is stored but not applied, and the blog renders
with one of the built-in templates. Everything else here works on the free plan.
