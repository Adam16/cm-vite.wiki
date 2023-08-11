## Build directory structure

- `/target`
  - `/resources`
  - `/themes`

### Resources

- THEME-METADATA
  - `[name]-theme.xml` (theme definition [Theme Config Reference](https://documentation.coremedia.com/cmcc-11/artifacts/2307/webhelp/frontend-en/content/ThemeConfigReference.html))
- `themes` (Web resources from /src/*)
- `WEB-INF` (freemarker files)

### Themes

- `[name]-theme.zip` (files from resources directory)
- `[name]-update.zip` (last changed source(s))
