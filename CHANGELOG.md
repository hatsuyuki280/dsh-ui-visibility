# Changelog

## 0.2.0

- New per-rule `allowProtected` opt-in: allows a rule to hide elements **inside the sidebar** (for example a footer widget) while the sidebar root, approval dialogs, the settings page, and every protected root stay unhideable.
- Tests: client coverage for the sidebar opt-in, the sidebar root, approval subtrees, and dialog subtrees; host schema default/enable coverage.
- Docs: README and `docs/SELECTORS.md` describe the option and its boundary.

## 0.1.1

- No runtime behavior changes.
- Release pipeline migrated to npm **OIDC trusted publishing**; no long-lived `NPM_TOKEN` in the publish workflow.
- GitHub Actions pinned to `actions/checkout` v7.0.1 and `actions/setup-node` v7.1.0; CI runs on `ubuntu-26.04`.
- Publish workflow now verifies the npm version is live before packing the release asset, creates `dist/` explicitly, and avoids creating a GitHub Release for a staged-only publish.
- README/CONTRIBUTING release docs update for trusted publishing.

## 0.1.0

- Initial release: per-rule desktop/mobile visibility for DSH Web UI elements.
- Default rules: Token 吉祥物, Memory 浮窗, Live2D 桌宠, VRM 桌宠 (package defaults: desktop visible / mobile hidden; each profile can override).
- Mobile-only reposition of better-sidebar's `[data-dsh-dock-fallback]`, including `env(safe-area-inset-top)` offset for notched phones.
- Settings page (Settings → 插件显示与隐藏): enable/desktop/mobile toggles, add/remove custom selectors, editable mobile media query, save/discard.
- Comma-separated selector lists are gated per branch; `>` child combinators are supported.
- Selector/media validation: CSSOM + balance checks, rejects comments/braces/unclosed quotes, 200-rule/500-char/300-char limits.
- Protected-UI guard: refuses selectors that can hide the DSH root, approval dialog, settings page, or sidebar.
- Emergency bypass: `?uivis=off` disables injected hiding while keeping the settings section.
- Atomic save with `expectedRevision`; checks every fallback `set()` result; clears stale "已保存" status on edits.
- Lifecycle fixes: config subscription disposal, legacy media-listener cleanup, per-instance settings style, HMR attribute ownership.
- Accessibility: labelled inputs, row-specific delete labels, live status region.
- Compatibility metadata moved to `engines.dsh`; package repository/homepage/bugs/author added.
