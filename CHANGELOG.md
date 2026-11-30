# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Documentation

- The README's `## Upgrading` section carries a note for 2.3 ([#71](https://github.com/cuonggt/kaze/pull/71)). That section keeps one for every version that needs it, and 2.3 needed one: `@vueuse/core` 15 raises the Vue stack's Node floor to 22.12, which [#70](https://github.com/cuonggt/kaze/pull/70) recorded in the installation section for new projects while an application upgrading an existing Vue stack read nothing about Node at all.

## [2.3.0] - 2026-11-30

### Changed

- The Vue stub moves to `@vueuse/core` 15, `^12.8.2` → `^15.1.0` ([#69](https://github.com/cuonggt/kaze/pull/69)). This is one of the two majors `.github/dependabot.yml` keeps out of automated pull requests, so it is the install-and-build pass that comment asks for.

  Nothing in the stub had to change. The two helpers it uses came through three majors intact. `UseVModelOptions` is declared exactly as 12.8.2 declared it, `useVModel` keeps both of its overloads and carries no deprecation marker, and the implementation still branches on `passive` the same way — so `Components/ui/input/Input.vue` and `Components/ui/sidebar/SidebarProvider.vue` keep it rather than moving to Vue's own `defineModel`.

  `reactiveOmit` is the one that was rewritten. The 18 reka-ui wrappers under `Components/ui/` use it to forward props minus `class`, and 15 serves it from a proxy view over the source object rather than the `reactiveComputed` snapshot 12.8.2 built. The two forms those components rely on, `v-bind="delegatedProps"` and `v-bind="{ ...delegatedProps, ...$attrs }"`, produce identical results on both versions — checked across key enumeration, object spread, `in`, a JSON round trip, multi-key and array-form omission, the predicate overload, and reactive propagation from the source.

  `reka-ui` carries a `@vueuse/core` `^14.1.0` dependency of its own, so a scaffolded application installs two copies: 15.1.0 at the top level and 14.4.0 nested under `reka-ui`. It installed two before this as well, 12.8.2 and 14.4.0, so the bump neither causes nor cures that. Pinning the stub to `^14` instead would collapse them into one tree, at the cost of sitting a major behind.

  The Node floor rises with it. `@vueuse/core` 15 declares `node >= 22`, where vite 8 and `@vitejs/plugin-vue` 6 both accept `^20.19.0 || >=22.12.0`, so Node 20 no longer builds the Vue stack.

- Both Inertia stubs take their dependency bumps, no majors among them ([#65](https://github.com/cuonggt/kaze/pull/65), [#66](https://github.com/cuonggt/kaze/pull/66)).

  | package | from | to |
  |---|---|---|
  | vite | ^8.3.4 | ^8.4.0 |
  | axios | ^1.6.4 | ^1.21.1 |
  | lucide-react, @lucide/vue | ^1.61.0 | ^1.81.0 |
  | @types/node | ^26.6.5 | ^26.6.11 |
  | tailwind-merge | ^3.7.0 | ^3.7.1 |
  | @types/react | ^19.3.0 | ^19.3.3 |
  | vue | ^3.5.44 | ^3.5.46 |

  Every one of these ranges already admitted the version it moves to, and the stubs ship no lockfile, so a fresh `npm install` was resolving to them before this. What moves is the floor each scaffolded application records.

  The two pull requests these replace would have taken Vite the other way, `^8.3.4` down to `^6.4.5`. They were opened while npm's `latest` for Vite was still 6.x — Dependabot follows that tag, and the stubs had gone to 8 by hand in 1.3.0. The React stub's CI caught it, because `@vitejs/plugin-react` 6 requires Vite 8 and npm refused to resolve the pair; the Vue stub's passed, because `@vitejs/plugin-vue` 6 still accepts Vite 6, so merging it would have been a silent downgrade. Recreating both once Vite 8 held the `latest` tag produced the bumps above instead.

### Documentation

- The README names a Node prerequisite for the first time ([#70](https://github.com/cuonggt/kaze/pull/70)). Both Inertia stacks have always needed Node — `kaze install` runs a package install and a Vite build for them, with pnpm or yarn when the application already has that lockfile and npm otherwise — while the installation section spoke only of Ruby. `@vueuse/core` 15 is what made the floor worth stating: vite 8 and both of its plugins ask for `^20.19.0 || >=22.12.0`, and vueuse narrows the Vue stack to `>=22`, so Vue needs Node 22.12 or newer while React is also happy on 20.19. The Hotwire stack needs no Node at all.

### Internal

- `typescript` stays at `^5.9.3` in the Vue stub, and the gap to the React stub's `^7.0.2` is a standing constraint rather than drift. The second major Dependabot holds back was meant to close that gap in this pass. It cannot, and the reason is already in the repository's own history: the Vue stub *was* on `^7.0.2`, from [#25](https://github.com/cuonggt/kaze/pull/25) until [#30](https://github.com/cuonggt/kaze/pull/30) put it back to 5, with nothing recorded at the time to say why.

  TypeScript 7 is the native compiler and ships no JavaScript API — `node_modules/typescript/lib` holds `tsc.js` and a path helper, and the package exports no `lib/typescript.js`. `@vue/compiler-sfc` needs that API: `vue/compiler-sfc/register-ts.js` hands it `() => require('typescript')`, and it reaches for `ts.findConfigFile` and `ts.sys` whenever `defineProps<T>()` names a type imported from another package. Under 7.0.2 that call throws `TypeError: ts2.findConfigFile is not a function` and `vite build` stops with 32 errors across `Button.vue`, `Checkbox.vue`, `Dialog.vue`, `DialogTrigger.vue` and `Label.vue` — every component whose props extend a `reka-ui` type. `tsc` itself exits 0, so a typecheck-only run sees nothing wrong; it is the build that fails.

  [#28](https://github.com/cuonggt/kaze/pull/28) met this head on and worked around it, spelling the props out inline under a note reading *"the SFC compiler cannot resolve types imported across packages in this build"*. [#30](https://github.com/cuonggt/kaze/pull/30) then took the other side of the trade: it deleted those hand-maintained copies in favour of `defineProps<LabelProps & …>()` and the rest of reka-ui's real prop types, and dropped TypeScript to 5.9.3 in the same commit to pay for them. Reinstating 7 now means undoing that — re-inlining and then maintaining the props of five primitives against upstream — which is a worse bargain than waiting. The React stub never meets any of this because `.tsx` compiles with its types erased and nothing needs resolving at build time. Vue 3.6 is no escape either: `@vue/compiler-sfc` 3.6.0-rc.17 still makes the same `findConfigFile` call, and 3.6 is not released.

  `vue-tsc` is a second, independent blocker on the same move. `@volar/typescript` and `@volar/language-service` both declare `peerOptional typescript: "<7"`, and `vue-tsc` 3.3.14 aborts before doing any work, with `ERR_PACKAGE_PATH_NOT_EXPORTED` for `typescript/lib/tsc`. It is also the only thing that makes `npm install` print `ERESOLVE overriding peer dependency` twice against TypeScript 7 — dropping it leaves the install silent and 14 packages lighter, which is the shape the eventual change will take once the compiler can run. It stays because on 5.9.3 it works, and it is the only tool in the stack that typechecks a single-file component at all: `tsc` reads the `.ts` modules and the `*.vue` shim in `app/javascript/types/vue-shims.d.ts`, never a component. Its `^3.3.13` range already resolves to 3.3.14, so nothing there needed moving.

  Checked by scaffolding a Rails 8.1 application per stack the way `tests.yml` does. On 5.9.3 the Vue stack installs with no `ERESOLVE` output, `vue-tsc` and `tsc` both exit 0, `vite build` succeeds and the application's 60 tests pass. Swapping only `typescript` to `^7.0.2` leaves `tsc` green and breaks the build. React on 7.0.2 and hotwire both stay green throughout.

- CI now tests an upgrade, not just an install. A `Test Upgrade` job per stack creates a Rails application, installs the **released** gem into it, writes work of the application's own beside Kaze's, upgrades with the checkout under review, and then checks every one of those files is byte for byte what it was before running the application's test suite. No version is pinned, so it never goes stale; once a release matches the checkout the job becomes the re-run case, which is how `config/environments/test.rb` came to be emptied.

  The fixture moved to `test/support/own_work.rb` and is now shared with the gem's unit tests, so the two cannot drift, and `ruby test/support/own_work.rb verify .` is what the job runs. Every file in it is inert on purpose: the job boots, typechecks and tests a real application, so a fixture needing a column or a JSX runtime would fail the job for reasons that have nothing to do with upgrading.

  Checked against the code 2.2.1 fixed, which is the point of it. Upgrading with 2.2.0 leaves the verify step reporting `109 bytes became 0` and exiting 1, while the upgrade command itself still exits 0 — and the test step fails separately, because an emptied `test.rb` stops the application booting at all. Against master both pass.

- The gem's tests now run install and upgrade over an application that has work of its own, rather than an empty directory. A shared `OWN_WORK` fixture puts a couple of migrations, a model, a component, an initializer, a factory and two tests in the same directories Kaze writes to, and `assert_own_work_untouched` checks every one of them byte for byte afterwards.

  This is the gap behind 2.2.1. The migration rewrite emptied an application's own migrations for two years, and nothing caught it because every fixture and every upgrade test held nothing but Kaze's own files — there was no one else's work there to destroy. The same blind spot covered `install_tests` copying over someone's tests and `enable_test_cache_store` truncating a config file.

  Eight tests use it, across the three surfaces that touch files an application already had: `install_migrations`, `install_tests` and `enable_test_cache_store`, plus the upgrade's `removable_paths` and `remove_paths`. Each was checked by mutation: restoring both 2.2.1 defects fails four of them, wiping a test directory before copying into it fails another, and a pattern that silently matches nothing fails two more.

- Development dependencies: minitest `~> 5.0` → `~> 6.1` in the gemspec and 5.27.0 → 6.1.0 in `Gemfile.lock`, railties 8.1.4 → 8.1.4.1, prettier 3.9.10 → 3.10.1 ([#62](https://github.com/cuonggt/kaze/pull/62), [#64](https://github.com/cuonggt/kaze/pull/64)). `Gemfile.lock` is not shipped and development dependencies are not installed by `gem install kaze`, so this reaches contributors and CI only.

- The root `pnpm-lock.yaml` catches up with the stub manifests, which clears a high `follow-redirects` advisory (1.16.1, patched in 1.16.2; the refreshed lockfile resolves 1.16.3). Dependabot updates the two stub `package.json` files but not this lockfile, so it still described axios 1.20.0 — and through it the vulnerable `follow-redirects` — after [#65](https://github.com/cuonggt/kaze/pull/65) and [#66](https://github.com/cuonggt/kaze/pull/66) had moved both stubs to axios `^1.21.1`. Nothing shipped was affected: `spec.files` leaves the lockfile out, the stubs carry none of their own, and no workflow installs from it.

  `pnpm-workspace.yaml` is new, and is what makes the refresh possible. The lockfile has carried importers for `.` and both stub directories since [#22](https://github.com/cuonggt/kaze/pull/22), where Dependabot's own regeneration added them, but nothing in the repository ever declared that workspace — so a plain `pnpm install` would prune both stub importers and shrink the lockfile to prettier alone. The file states what the lockfile already assumed, and `pnpm install --frozen-lockfile` now passes across all three projects.


## [2.2.1] - 2026-10-27

### Added

- The install now says what to do next: `Run bin/rails db:prepare to apply the migrations Kaze installed.` A new application reaches its migrations through `bin/setup`, but an upgrade has no such step, so 2.2.0 handed existing applications the two factor settings page and login challenge while their database still had none of the columns behind them. The `## Upgrading` section of the README says it too.

### Fixed

- `kaze install` and `kaze upgrade` no longer empty files. `replace_in_file` wrote the result of `String#gsub!` back to disk, and the bang form returns `nil` when it matched nothing — so `File.write` truncated the file to nothing. Every call site passes a pattern that can legitimately be absent, either because an earlier install already applied it or because the application edited it out, and each of those was a file silently destroyed. It is `gsub` now, which returns the string unchanged when it matches nothing.

  Two files were reachable this way. An application's own migrations were emptied on the **first** upgrade: the rewrite that stamps the Rails version into Kaze's migrations walked the whole of `db/migrate`, and the pattern it uses only fits the ones Kaze ships, since a generated migration already carries its `[8.1]` suffix. `rails db:migrate` did not complain, because the version was already recorded and Rails never read the file again — the loss surfaced later, as `NameError: uninitialized constant` on a rollback, or as a schema that could no longer be rebuilt from its migrations. This dates from 2024-07-01 and has been in every release since; it took an application with a migration of its own to show, which is why neither the test suite nor the 1.4.0 upgrade test caught it. The rewrite is now scoped to the files Kaze copied.

  `config/environments/test.rb` was emptied on the **second** upgrade, and on any upgrade of an application already on 2.2.0. `enable_test_cache_store` rewrites `:null_store` to `:memory_store`, so a second run found nothing to match and truncated the file; the suite then came apart with 15 failures and 31 errors. That one was introduced in 2.2.0, a few hours before this fix.

- `install_migrations` no longer crashes if `bin/rails version` prints something unexpected, for the same reason: it called `gsub!` on the output and then `split` on the result.

## [2.2.0] - 2026-10-27

### Added

- Rate limiting on the login and two factor forms. Six digits is small enough to guess given enough tries, so the challenge caps attempts at five a minute, keyed on the account being challenged rather than the address — moving between addresses buys no extra attempts. Login is capped at ten a minute, keyed on the email being tried, so one account under attack cannot lock anyone else out.

  Rails counts these in the cache, and a generated application uses the null store in test, which accepts every write silently and would let a limit pass as working while doing nothing. The installer now switches the test environment to the memory store so the behaviour is real and testable; development and production already have real stores. `test_helper.rb` clears the cache between tests, since rate limits outlive the transaction a test is rolled back in and rolled-back ids get reused.

- A two factor settings page, at `/settings/two-factor` and in the settings sub-navigation, where two factor can be turned on and off. Turning it on shows a QR code to scan and the key to type if scanning is not possible, and is not finished until a code from the authenticator app is confirmed. Once on, the page lists the eight recovery codes and can regenerate them.

  Turning it off asks for the current password. Removing a protection should take more than a session someone else may be holding.

- A two factor challenge in the login flow. Where a user has two factor enabled, a correct password no longer starts a session: it holds them in a challenge and asks for a code from their authenticator app, or one of their recovery codes. Users without two factor are unaffected and log straight in as before.

  `SessionGuard#attempt` has been split, so `validate` checks credentials and returns the user without starting a session, and `attempt` is that plus `login`. `Auth::LoginForm` uses the first and exposes the user it found, leaving the controller to decide whether a second factor is still owed. A `TwoFactorChallenge` object holds the pending user in the session and nothing else, so an abandoned challenge grants nothing, and it expires after five minutes because a challenge left open is a password already given. The session id is rotated when the challenge completes, so a session fixed before the password was given cannot survive the second factor.

- The groundwork for two-factor authentication: a `TwoFactorAuthenticatable` concern on `User`, the columns it needs, and `rotp` and `rqrcode` as dependencies. Nothing is wired into the login flow or the settings area yet — that comes next — so this changes nothing a user can see.

  Setup is two steps on purpose, as it is in Laravel's kits. `prepare_two_factor` generates a secret and eight single-use recovery codes, and `confirm_two_factor` only marks the account protected once the user has read a working code back. Walking away halfway leaves the account exactly as it was rather than locked out. Codes verify with a step of drift either side, so a slightly wrong clock or a code typed as it expired still works.

  The secret and the recovery codes are encrypted at rest with Active Record Encryption. That normally needs three keys a generated application does not have, so a new `config/initializers/active_record_encryption.rb` derives them from `secret_key_base` — encrypted attributes work from the first boot with no extra setup. The trade-off is that rotating `secret_key_base` makes existing ciphertext unreadable; the initializer says so and points at `bin/rails db:encryption:init` for anyone who would rather manage the keys separately.

### Fixed

- The first `bin/rails test` run of an Inertia application no longer fails to build its frontend. Vite Ruby builds assets on demand and guards that with a mutex, which only holds within a single process — but `test_helper.rb` runs the suite under `parallelize(workers: :number_of_processors)`, so every forked worker started its own `vite build` against the same manifest, and a worker that read the file while another was writing it died with `Unexpected end of JSON input`. The tests that followed reported the symptom rather than the cause: `Vite Ruby can't find entrypoints/application.tsx in the manifests`.

  Only a first run is exposed, since afterwards there is nothing left to build — which is why this looked like a local flake for as long as it did, and why re-running always cleared it. A fresh checkout on CI is a first run every time, so CI was exposed on every build and had simply been winning the race; it started losing once the two factor work grew the suite. On a ten-core machine a cleared build failed two runs in three.

  `test_helper.rb` now builds once in the parent process before the workers fork, which leaves them nothing to race over, and stops with the reason if that build fails rather than letting it surface three screens later as a missing entrypoint. The Hotwire stack has no Vite and is unaffected.

### Documentation

- A README section on two factor authentication. The feature spans four pull requests and touches the login flow, the settings area and the database, and none of it was written down anywhere a user would look. The section covers the two-step setup, the challenge and the recovery codes, the password gate on turning it off, and the `TwoFactorAuthenticatable` concern for anyone driving it from their own code.

  It also states the one consequence of deriving the encryption keys from `secret_key_base`: rotating that key makes existing two factor secrets unreadable, and anyone who had it turned on has to set it up again. That belongs in the README rather than only in a comment in the initializer, since the person who rotates a secret is not usually the person reading initializers.

||||||| 1466c8e

### Internal

- `bin/release` now promotes the changelog itself, and refuses to run when the ground is not safe. Cutting 2.1.1 showed the old script had drifted out of step with the project: it bumped `lib/kaze/version.rb` in one commit and left the `[Unreleased]` heading to be promoted in another, which puts a commit on master where the version and the newest changelog heading disagree — exactly what the gem's own test suite asserts against. Both now move in the same commit.

  It also had no `set -e`, so a failed `git push` went on to tag the commit and publish the gem anyway. It now stops at the first failure, and checks before touching anything that the branch is master, the tree is clean, master and origin agree, the tag does not already exist, and `[Unreleased]` actually has something in it. The test suite runs before the push rather than after.

## [2.1.1] - 2026-10-25

### Fixed

- User-visible text now reads the same across the three stacks and within a page. Hotwire's login button said "Login" where React and Vue said "Log in", which is what prompted this — but the sweep found the real problem was that the 2.0.0 settings area introduced sentence case ("Profile information", "Delete account") while the auth pages kept the title case inherited from Breeze ("Reset Password", "Confirm Password"), so the two conventions met inside the same screen. The delete-account page had a "Delete account" heading directly above a "Delete Account" button.

  Everything settles on sentence case, matching the settings area and Laravel's current kits: "Log in", "Log out", "Reset password", "Confirm password", "Current password", "New password", "Delete account", "Email password reset link", "Resend verification email", and the "Forgot password" and "Email verification" page titles. Mailer copy is left in title case — a different surface, and Laravel's reset email keeps it too.

### Documentation

- Screenshots and badges in the README. A starter kit whose selling point is what it looks like had no picture of itself anywhere — someone evaluating Kaze had to install it to find out. Three captures of the real scaffolded application cover the sidebar shell, the settings area and both themes, at 48 KB in total and outside the gem's packaged files.

- A README section on the frontend. The 2.0.0 redesign is the largest change this project has had and the README described none of it — what shadcn/ui means here, that the primitives are yours to edit, how to add more with `npx shadcn@latest add`, the capitalised `@/Components` alias that will bite anyone hand-writing an import, the token and appearance systems, and why the Hotwire stack hand-rolls its own equivalents.

### Internal

- A test suite for the gem itself, run by `rake test` and by a new `Gem Tests` job in CI. Until now the only automated coverage was the scaffolded applications' own tests, which exercise the stubs but never the code that copies them.

  The bulk of it covers `kaze upgrade`, since that is the part that deletes files from a real application: that a directory is pruned only once empty, that one still holding someone else's work survives along with the file in it, that nothing above `app/` is ever touched, and that a path missing from the application is skipped rather than raised on. The rest pins the removal manifests — no listed path may still be shipped by the stubs, which would have `upgrade` delete a file the install puts straight back — and checks that `lib/kaze/version.rb` matches the newest changelog heading, so a release cannot ship a version the changelog does not describe.

  The tests are excluded from the built gem.

## [2.1.0] - 2026-10-22

### Added

- A `kaze upgrade [STACK]` command. Kaze copies files into an application and does not own them afterwards, so `kaze install` cannot tell a leftover from an older version apart from something you wrote, and has always left both alone. `upgrade` resolves that by asking instead of guessing: it lists the files an earlier Kaze installed that this version no longer ships, waits for you to agree, removes them, and then runs the normal install.

  Only paths Kaze itself shipped are ever offered — the list per stack is fixed in the source, so nothing you added alongside them can be caught by it, and a directory is removed only once it is empty. `--dry-run` prints the list and stops; `--force` skips the prompt for scripts. Declining exits non-zero and changes nothing.

  This replaces the manual file list in the 2.0.0 upgrade notes below. On the React stack it is the difference between an upgraded application building and not: `tsc` typechecks every file under `app/javascript`, so the old `Pages/Profile/Edit.tsx` fails the build until it is gone.

## [2.0.1] - 2026-10-22

### Fixed

- `kaze install` run through `bundle exec` no longer fails to build gems with native extensions. Bundler exports `RUBYOPT` and `BUNDLE_*` so child processes join its bundle, which is wrong for a nested bundler call: the `bundle add` that kaze shells out to inherited them, and `extconf.rb` then loaded `bundler/setup` and tried to resolve a lockfile needing the very gem it was about to compile, failing with `Could not find bcrypt-… in locally installed gems`. The bundler shell-outs now run inside `Bundler.with_unbundled_env`.

  The README's own instructions — `gem install kaze` then `kaze install` — were never affected, because that runs outside bundler. This reached `bundle exec kaze install`, which is how kaze's CI invokes it and how anyone who adds kaze to their Gemfile would.

## [2.0.0] - 2026-10-22

### Added

- The frontend is rebuilt on [shadcn/ui](https://ui.shadcn.com), following Laravel's [react](https://github.com/laravel/react-starter-kit) and [vue](https://github.com/laravel/vue-starter-kit) starter kits ([#27](https://github.com/cuonggt/kaze/pull/27), [#28](https://github.com/cuonggt/kaze/pull/28), [#29](https://github.com/cuonggt/kaze/pull/29), [#30](https://github.com/cuonggt/kaze/pull/30), [#31](https://github.com/cuonggt/kaze/pull/31), [#32](https://github.com/cuonggt/kaze/pull/32), [#33](https://github.com/cuonggt/kaze/pull/33), [#34](https://github.com/cuonggt/kaze/pull/34)). shadcn copies source into the project rather than shipping a package, which is how Kaze already works, so the primitives are vendored into `Components/ui` and are yours to edit.

  A design token layer comes with it. Colour is now `bg-background`, `text-muted-foreground`, `border-sidebar-border` and so on, resolving through oklch variables defined once per stylesheet, instead of `bg-white dark:bg-gray-800` repeated per element. A `components.json` records the aliases so `npx shadcn@latest add <component>` lands in the right place — note that Kaze uses a capitalised `@/Components`, which that file already reflects.

  Thirteen primitives for each Inertia stack: button, input, label, checkbox, dialog, dropdown-menu, separator, skeleton, sheet, tooltip, avatar, breadcrumb and sidebar, plus a `cn` helper in `lib/utils`. React builds on Radix, Vue on reka-ui.

- A collapsible sidebar replaces the top navigation bar in all three stacks. It collapses to icons, becomes a drawer below `md`, and remembers its state in a `sidebar_state` cookie that the server reads back, so the first paint matches the last choice rather than flashing open.

  There is no shadcn for Hotwire, so its sidebar is hand-rolled in Alpine and ERB against the same tokens, with the lucide icons inlined through a new `IconComponent` since Hotwire has no npm.

- A settings area at `/settings/profile`, `/settings/password` and `/settings/appearance`, replacing the single profile page ([#35](https://github.com/cuonggt/kaze/pull/35), [#36](https://github.com/cuonggt/kaze/pull/36)). `/settings` redirects to the profile page. Each has its own breadcrumb and page title, and the delete-account form stays on the profile page.

### Changed

- **The profile page has moved and its routes with it.** `/profile` is now `/settings/profile`, and password updates post to `/settings/password` rather than to the profile page. The route helper names are unchanged — `profile_edit_path` still exists, it just points somewhere new — so an application that uses the helpers rather than hard-coded paths needs no edit. `password_edit_path` and `appearance_edit_path` are new. `ProfileController` and `PasswordController` become `Settings::ProfileController`, `Settings::PasswordController` and `Settings::AppearanceController`.

- The `dark` variant is redefined, in all three stylesheets:

  ```css
  /* was */ @custom-variant dark (&:where(.dark, .dark *));
  /* now */ @custom-variant dark (&:is(.dark *));
  ```

  `:where()` contributes no specificity, so a `dark:` utility tied with its light counterpart and won or lost on the order Tailwind happened to emit them in — `dark:text-black` lost to `text-white` on the same element. `:is()` gives the variant the higher specificity, which is what Laravel's kits use. If you have written a `dark:` override that was silently losing, it will now apply; if you wrote one that depended on losing, it will not.

- The Vue stack pins `typescript` to `^5.9.3`, down from `^7.0.2` ([#30](https://github.com/cuonggt/kaze/pull/30)). `@vue/compiler-sfc` needs filesystem access to resolve prop types that cross a package boundary, which the vendored primitives do, and the resolver it uses is not compatible with TypeScript 7. The React stack stays on 7.

### Removed

- The hand-rolled components the shadcn primitives replace: `PrimaryButton`, `SecondaryButton`, `DangerButton`, `TextInput`, `InputLabel`, `Checkbox`, `Modal`, `Dropdown`, `NavLink` and `ResponsiveNavLink` from both Inertia stacks, `DropdownLink` from the Vue stack, and `NavLinkComponent` and `ResponsiveNavLinkComponent` from Hotwire. The buttons, inputs and labels map onto `Button`, `Input` and `Label` with a variant; the navigation links have no successor, because the sidebar replaced what used them.

### Fixed

- `kaze install` exits non-zero when it fails. Every step is guarded, so the installer already stopped at the first failure and withheld its success message — but the process still exited 0, so a script or CI job saw a green step over a half-installed application. This is the same class of silent failure as [#11](https://github.com/cuonggt/kaze/issues/11), in the exit code rather than the output. Anything that runs `kaze install` unattended and currently passes over a failure will now fail, which is the point.

### Upgrading

Kaze scaffolds rather than vendors, so nothing changes under an existing application on its own. Re-running `kaze install` over one built with 1.4.0 or earlier does **not** remove what this release replaced — the installer copies files in and never deletes, deliberately, since by then they are yours and may be edited. The replaced files are left behind for you to delete:

| stack | left behind |
|---|---|
| all | `app/controllers/profile_controller.rb`, `app/controllers/password_controller.rb` |
| react, vue | `app/javascript/Components/{PrimaryButton,SecondaryButton,DangerButton,TextInput,InputLabel,Checkbox,Modal,Dropdown,NavLink,ResponsiveNavLink}`, `DropdownLink` on vue, and the whole of `app/javascript/Pages/Profile/` |
| hotwire | `app/components/{nav_link,responsive_nav_link}_component.rb`, `app/views/layouts/_navigation.html.erb`, and the whole of `app/views/profile/` |

On the React stack this is not optional: `tsc` typechecks every file under `app/javascript`, and the stale `Pages/Profile/Edit.tsx` still passes a `header` prop that the layout no longer takes, so the build fails until that directory is gone. Vue and Hotwire build and run with the stale files in place — they are dead weight rather than a break, since nothing routes to them any more.

## [1.4.0] - 2026-10-21

### Added

- An appearance preference — light, dark or system — on the profile page of all three stacks ([#26](https://github.com/cuonggt/kaze/pull/26)). The stubs already carried 315 `dark:` classes, but nothing could reach them: `dark:` followed `prefers-color-scheme`, so an application took whatever the operating system said. The choice is stored in `localStorage`, and system follows the device and tracks it live.

  Each stylesheet now redefines the variant, since Tailwind v4 no longer configures dark mode in JavaScript:

  ```css
  @custom-variant dark (&:where(.dark, .dark *));
  ```

  The layouts apply the resulting `dark` class in an inline `<head>` script before first paint, so the page never flashes the wrong theme. A consequence worth knowing: the theme now depends on JavaScript, so with scripting disabled an application always renders light where it previously followed the operating system.

### Fixed

- Dark mode gaps that were already broken for anyone whose operating system was set to dark, and which the preference control made obvious. React's `AuthenticatedLayout` carried one `dark:` class where Vue's had fifteen, leaving a white navigation bar and header above a dark page; the missing variants are ported from the Vue layout. Four wrappers lacked `dark:bg-gray-900`, leaving a light grey page behind dark cards — hotwire's application layout, React's `AuthenticatedLayout` and `GuestLayout`, and the Inertia ERB wrappers for both stacks.

## [1.3.1] - 2026-10-21

### Changed

- `required_ruby_version` is now `>= 3.4.0`, up from `>= 3.1.0`. Rails 8.1 cannot be parsed by Ruby 3.3 — actionview uses syntax Ruby 3.4 introduced — so a Kaze-scaffolded application has never actually worked below 3.4, and the gem page advertised a floor that the README already contradicted.

## [1.3.0] - 2026-10-21

### Changed

- Both Inertia stacks move to Inertia.js 3 ([#25](https://github.com/cuonggt/kaze/pull/25)). The versions are chained rather than independent: Inertia 3's React adapter requires React 19, and `@vitejs/plugin-react` 6 requires Vite 8, so the whole front end moves together.

  | package | from | to |
  |---|---|---|
  | @inertiajs/react, @inertiajs/vue3 | ^2.0.0 | ^3.9.1 |
  | react, react-dom | ^18.2.0 | ^19.3.1 |
  | @vitejs/plugin-react | ^4.2.0 | ^6.1.2 |
  | @vitejs/plugin-vue | ^5.0.5 | ^6.0.10 |
  | typescript | ^5.6.3 | ^7.0.2 |
  | vite | ^6.4.4 | ^8.3.4 |
  | @types/node | ^18.13.0 | ^26.6.5 |
  | vue | ^3.4.27 | ^3.5.44 |
  | vue-tsc | ^2.0.21 | ^3.3.13 |
  | vite-plugin-rails | ^0.5.0 | ^0.6.0 |

- The React entrypoint resolves pages differently. Inertia 3 narrowed its resolver type so that a promise of a module object is no longer accepted, and `resolvePageComponent` now unwraps `default` itself and is typed with the exported `ResolvedComponent`.

### Added

- Both Inertia stacks install `config/initializers/inertia_rails.rb`. Inertia 3 reads the initial page from a `<script type="application/json">` element and expects a `data-inertia` head attribute; `inertia_rails` supports both but defaults to the v2 behaviour, so without this the client loads and renders nothing. The initializer also sets `always_include_errors_hash`, which becomes the default in InertiaRails 4.0.

### Internal

- Dependabot watches bundler, npm and GitHub Actions weekly. Majors are held back for the two stub manifests, since a major there changes the starter kit and needs an install-and-build pass across all three stacks ([#20](https://github.com/cuonggt/kaze/pull/20))
- The nightly schedule lives in its own workflow ([#19](https://github.com/cuonggt/kaze/pull/19)). GitHub disables a workflow carrying a `schedule:` trigger after 60 days without repository activity, and disables its other triggers with it — which is how CI came to be switched off for the twelve months before 1.2.0. An idle stretch can now cost only the nightly run, never pull request CI.
- `actions/checkout` 4 → 7, prettier 3.3.2 → 3.9.10 ([#21](https://github.com/cuonggt/kaze/pull/21), [#22](https://github.com/cuonggt/kaze/pull/22))

## [1.2.1] - 2026-10-21

No changes to scaffolding behaviour. Packaging, documentation and CI only.

### Added

- This changelog. It ships in the gem and is linked from the RubyGems page through `changelog_uri`

### Changed

- `homepage` and the README point at `github.com/cuonggt/kaze`, the current repository URL, rather than the `gtkvn` name that redirects to it
- Updated development dependencies, clearing 62 Dependabot advisories against `Gemfile.lock`. The lockfile is not shipped in the gem, so this affects contributors and CI only ([#16](https://github.com/cuonggt/kaze/pull/16))
- CI reports a single stable `Stub Tests` check alongside the per-stack jobs, so branch protection no longer depends on job names generated from the test matrix ([#18](https://github.com/cuonggt/kaze/pull/18))

### Documentation

- Recorded that Kaze targets Rails 8.1 on Ruby 3.4, and that Rails 8.0 is not supported ([#17](https://github.com/cuonggt/kaze/pull/17))

## [1.2.0] - 2026-10-21

### Fixed

- `kaze install` no longer fails on current Rails. The `bin/bundle` fallback added in 1.1.0 only covered `install_gems` and `remove_gems`; all three stacks still invoked `bin/bundle` directly to add `tailwindcss-rails`. Rails has not generated that binstub since 7.1, so the step failed, `tailwindcss-rails` never reached the Gemfile, and the subsequent `tailwindcss:build` aborted with `UnrecognizedCommandError` ([#11](https://github.com/cuonggt/kaze/issues/11))
- A failed Tailwind or Node step now aborts the install instead of printing `Kaze scaffolding installed successfully.` over it. Exit statuses from these commands were discarded, so a completely failed build still reported success
- `run_command` reads subprocess output as UTF-8 and scrubs invalid bytes. Where no locale is configured — Docker images, CI containers, cron — Ruby tagged output as US-ASCII and any non-ASCII byte aborted the install with `invalid byte sequence in US-ASCII`. Vite triggered this on every Inertia install, via the check mark in its build summary

### Changed

- All three stacks migrated to Tailwind CSS v4 ([#14](https://github.com/cuonggt/kaze/pull/14)). `tailwindcss-rails` moves to `~> 4.0`, `config/tailwind.config.js` is removed, and the stylesheet entry point moves from `app/assets/stylesheets/application.tailwind.css` to `app/assets/tailwind/application.css`, which `tailwindcss-rails` 4.x expects. Configuration now lives in CSS: the Inter font as `@theme`, the forms plugin as `@plugin`, and the former `content` globs as `@source` directives. 76 renamed utilities were updated across the stubs, and Preflight's `cursor: default` on buttons is restored to `cursor: pointer`
- `tailwindcss`, `@tailwindcss/forms`, `autoprefixer` and `postcss` removed from the Inertia stubs. The gem's CLI builds the CSS and Vite only imports the result, so nothing consumed them
- Vite bumped to `^6.4.4` in the Inertia stubs, clearing two high and four moderate advisories ([#12](https://github.com/cuonggt/kaze/pull/12))

Together these take a freshly scaffolded Inertia application from seven npm advisories, five of them high, to zero.

### Internal

- CI runs against Rails 8.1 on Ruby 3.4, reports every matrix job rather than cancelling siblings on the first failure, and passes for the first time ([#13](https://github.com/cuonggt/kaze/pull/13), [#15](https://github.com/cuonggt/kaze/pull/15))

## [1.1.0] - 2025-10-31

### Fixed

- Fall back to the system `bundle` when `bin/bundle` does not exist. Incomplete; see 1.2.0

## [1.0.1] - 2025-02-03

### Fixed

- Remove the `hotwire_livereload_tags` helper when upgrading to hotwire-livereload v2 ([#10](https://github.com/cuonggt/kaze/pull/10))

## [1.0.0] - 2025-02-02

### Changed

- Pin `tailwindcss` to v3 ([#6](https://github.com/cuonggt/kaze/pull/6))
- Unpin the TypeScript version ([#7](https://github.com/cuonggt/kaze/pull/7))

### Fixed

- Type error in the Login component's `setData` call ([#9](https://github.com/cuonggt/kaze/pull/9))

## Earlier releases

Releases before 1.0.0 are not catalogued here. See the [tags](https://github.com/cuonggt/kaze/tags) for their history.

[Unreleased]: https://github.com/cuonggt/kaze/compare/v2.3.0...HEAD
[2.3.0]: https://github.com/cuonggt/kaze/compare/v2.2.1...v2.3.0
[2.2.1]: https://github.com/cuonggt/kaze/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/cuonggt/kaze/compare/v2.1.1...v2.2.0
[2.1.1]: https://github.com/cuonggt/kaze/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/cuonggt/kaze/compare/v2.0.1...v2.1.0
[2.0.1]: https://github.com/cuonggt/kaze/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/cuonggt/kaze/compare/v1.4.0...v2.0.0
[1.4.0]: https://github.com/cuonggt/kaze/compare/v1.3.1...v1.4.0
[1.3.1]: https://github.com/cuonggt/kaze/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/cuonggt/kaze/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/cuonggt/kaze/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/cuonggt/kaze/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/cuonggt/kaze/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/cuonggt/kaze/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/cuonggt/kaze/compare/v0.19.0...v1.0.0
