# kord: ship handoff

Status was checked on 2026-11-28. Nothing has landed on `main` since `9682cc5` (`chore: release 0.8.1`, 2026-07-14).

This doc works two ways: you can follow it by hand, or paste it into a local Claude Code session as the task.

## Where things stand

| Channel | Current | Target | Status |
|---|---|---|---|
| GitHub release | v0.8.1 | — | ✅ done |
| crates.io `kord` | 0.8.1 | — | ✅ done (**do not republish**) |
| npm `kordweb` | 0.7.1 (Dec 2023) | 0.8.1 | ⚠️ stale |
| `ghcr.io/twitchax/kord:latest` (OCI) | unknown | 0.8.1 | ❓ check |
| kord.twitchax.com (Fly) | unknown | 0.8.1 | ❓ check. Deploys are manual (`fly deploy --local-only`) |
| Branches `midi_training`, `copilot/fix-a685…` | dead | delete | 🧹 |

CI on `main` @ `9682cc5` is green. That run includes `test-web-server` and `test-web-client`, so the web crate is known to compile under the pinned nightly (`nightly-2026-07-14`).

**Do not run `cargo make publish-all`.** Its first step is `publish-crates`. Version 0.8.1 is already on crates.io, so `cargo publish` fails, and the task chain stops before it reaches npm and OCI. Run the individual tasks below instead.

---

## 0. Prereqs (about 2 min)

```bash
cd ~/path/to/kord && git checkout main && git pull --ff-only
git log -1 --oneline            # expect 9682cc5 chore: release 0.8.1

cargo make --version            # or: cargo binstall --no-confirm cargo-make
fly version && fly auth whoami  # Fly CLI + login
docker info >/dev/null && echo docker-ok   # --local-only deploy builds with local Docker
npm whoami                      # must be the account that owns `kordweb`
ls .hidden/fly.toml             # gitignored, so it only exists on your machine
rustup target add wasm32-wasip2 --toolchain nightly-2026-07-14   # OCI build target; not listed in rust-toolchain.toml
```

If `.hidden/fly.toml` is missing, regenerate it from the live app: `fly apps list` to find the app name, then `fly config save -a <app> -c .hidden/fly.toml`.

## 1. Find out what the site is actually running

```bash
fly status   -c .hidden/fly.toml
fly releases -c .hidden/fly.toml --image   # date + image of the last deploy; save the top image ref for rollback
```

- **Last deploy before ~2025-09-24:** the site predates the whole UI push (piano moved to the guess page, restyle, listen-page frequency diagram). Deploy it.
- **Last deploy after 2026-07-14:** the site is already shipped. Skip to step 3.
- **Anything in between:** it's partially shipped. Deploy anyway.

Eyeball check: open https://kord.twitchax.com. If the guess page has no piano, the site is old.

## 2. Deploy the site

The Dockerfile hasn't changed since 2025-09-20, and it has never been built against the July nightly bump. It is the most likely thing to break, so smoke-test it locally first:

```bash
cargo make docker-build          # docker build -f docker/Dockerfile -t twitchax/kord-web .
cargo make docker-run            # serves on http://localhost:8080
# Check: home loads, describe page works, guess page has the piano, listen page shows the frequency diagram.
```

If that's clean:

```bash
cargo make fly-deploy            # fly deploy -c .hidden/fly.toml --local-only
fly releases -c .hidden/fly.toml # new release at the top, status "complete"
curl -sI https://kord.twitchax.com | head -1   # expect 200
```

**Rollback:** `fly deploy -c .hidden/fly.toml --image <image ref saved in step 1>`.

**Likely failure modes:**
- *`cargo chef cook` fails on toolchain:* the base image is `cargo-chef:latest-rust-latest`, and rustup switches to the pinned nightly via `rust-toolchain.toml`. If it fails, it's usually a stale cargo-chef image: `docker pull lukemathwalker/cargo-chef:latest-rust-latest`.
- *`queries overflow the depth limit` during the hydrate build:* this was fixed in `e81423a` (`recursion_limit = "512"`). If you see it, you're building an old checkout.
- *Out of memory during the release link:* give Docker Desktop more RAM. The ML deps (burn) are heavy.

## 3. Publish npm `kordweb` 0.7.1 → 0.8.1

```bash
cargo make rename-npm-package    # wasm-pack build into ./pkg, then renames kord to kordweb
jq '{name, version}' pkg/package.json   # expect {"name":"kordweb","version":"0.8.1"}
cargo make publish-npm           # npm publish --access public (from ./pkg)
npm view kordweb version         # expect 0.8.1
```

`publish-npm` rebuilds through its dependency chain anyway. Running `rename-npm-package` first just lets you inspect `pkg/package.json` before anything goes public.

npm versions are immutable, so there's no rollback. If 0.8.1 turns out to be broken, run `npm deprecate kordweb@0.8.1 "<why>"` and ship 0.8.2.

## 4. Publish the OCI CLI image (`ghcr.io/twitchax/kord:latest`)

First check whether it's needed. https://github.com/twitchax/kord/pkgs/container/kord shows the last publish date. If it's after 2026-07-13, skip this step.

```bash
echo "$GHCR_PAT" | docker login ghcr.io -u twitchax --password-stdin   # PAT needs write:packages; wkg reads docker's creds
cargo make publish-oci           # builds wasm32-wasip2 CLI, then wkg oci push ghcr.io/twitchax/kord:latest

# verify
wkg oci pull ghcr.io/twitchax/kord:latest -o /tmp/kord.wasm
wasmtime run /tmp/kord.wasm describe Am7
```

Optional: also push a pinned tag so `latest` isn't the only ref. Run `wkg oci push ghcr.io/twitchax/kord:0.8.1 --file target/wasm32-wasip2/release/kord.wasm`.

## 5. Clean up branches

Both were verified as safe on 2026-11-28. `midi_training` has 0 commits that aren't on `main`. `copilot/fix-a685…` is from Aug 2025, has been abandoned, and is 234 commits behind `main`.

```bash
git push origin --delete midi_training copilot/fix-a685c566-3cbe-4297-a530-bdba1cbfb750
```

## 6. Optional: stop this from happening again

The root cause is that the site deploy is a manual step that lives only on your laptop, so "released" and "deployed" drifted apart. The fix is to deploy from CI when a `v*` tag is pushed:

1. Move `.hidden/fly.toml` to `fly.toml` in the repo root and commit it. Fly config normally holds no secrets, but double-check for `[env]` values first.
2. `fly tokens create deploy -a <app>`, then add it as repo secret `FLY_API_TOKEN`.
3. Add to `.github/workflows/build.yml`:

```yaml
  deploy_web:
    name: Deploy kord.twitchax.com
    needs: test
    if: startsWith(github.ref, 'refs/tags/v')
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: superfly/flyctl-actions/setup-flyctl@master
      - run: flyctl deploy --remote-only -c fly.toml
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

`--remote-only` builds on Fly's builders, so the runner never compiles the Docker image itself.

Trade-off: every tag now deploys the site. That's fine, because you only tag releases.

The same pattern works for npm (`NPM_TOKEN`) and ghcr (`GITHUB_TOKEN` with `packages: write`). That would turn `publish-all` into "push a tag."

---

## Done when

- [ ] `fly releases` top entry is dated today, and the site shows the piano on the guess page
- [ ] `npm view kordweb version` → `0.8.1`
- [ ] ghcr `kord:latest` was published after 2026-07-13, and `wasmtime run … describe Am7` works
- [ ] `git branch -r` shows only `main` (plus any `claude/*` branches)
- [ ] (optional) tag-triggered deploy job merged

## Not verified from the cloud session (sandbox couldn't reach these)

- Which version kord.twitchax.com is serving, and the Fly app name
- The ghcr image's last publish date
- Whether `.hidden/fly.toml` still exists on your machine
