![image](https://github.com/Rahuletto/better-lab/blob/main/public/og.png?raw=true)

# Better-Lab
A better alternative to SRM-Elab. Efficient, Fast, Zippy as hecc

## Why Better-Lab ?

- Mobile-First approach
- Faster and Snappier animations
- Efficient (~90% performance improvements)
- Better User-Experience
- Auto Sync with srm-elab and Better-Lab
- Support for all browsers possible

### Idea behind

> We made Better-Lab as we got frustrated to their buggy interface with RAM-hogging code editor (SRM uses Cloud9 Web IDE by AWS which is considered the worst web ide possible). So we decided to build with the knowledge we had.

## Development

Linting and formatting are handled by `oxlint` and `oxfmt`:

```bash
bun install          # install dependencies
bun run lint         # oxlint
bun run lint:fix     # oxlint --fix
bun run format       # oxfmt
bun run format:check # oxfmt --check
bun run build        # production build
```

