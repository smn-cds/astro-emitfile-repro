# Astro emitFile repro

This standalone playground exists to reproduce the following Astro dev warning.

```text
[WARN] [vite] [plugin:astro:scripts] context method emitFile() is not supported in serve mode. This plugin is likely not vite-compatible.
```

## Run

From the repository root:

```bash
npm run dev
```

## Notes

- This app uses only `astro`, `@astrojs/react`, `react`, `react-dom`, and `typescript`.
- The repro relies on the React integration being enabled in dev mode.
