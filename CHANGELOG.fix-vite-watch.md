### Fix: Vite config comment and watch flag

- Cleaned up a corrupted em-dash in a comment.
- Set `server.watch` to `false` when `DISABLE_HMR` is true to avoid passing `null` to Vite's watch option.

This file was committed programmatically by Copilot.
