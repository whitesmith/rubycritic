AGENTS.md
=========

Guidance for AI coding agents working in this repository. Humans should read
[CONTRIBUTING.md](CONTRIBUTING.md) first; this file covers what an agent needs
that is not obvious from a quick look at the tree.

What RubyCritic is
------------------

RubyCritic wraps static analysis gems (Reek, Flay, Flog) and produces a code
quality report. It is run by developers and in CI, not in production.

Layout:

* `lib/rubycritic/analysers/` — one analyser per metric (churn, complexity,
  smells, duplication, coverage). Helpers live in `analysers/helpers/`.
* `lib/rubycritic/commands/` — the top-level commands (`default`, `compare`,
  `ci`, `help`, `version`).
* `lib/rubycritic/generators/` — report output (HTML, JSON, console, lint,
  text).
* `lib/rubycritic/cli/` — option parsing from argv and from `.rubycritic.yml`.
* `lib/rubycritic/source_control_systems/` — git, mercurial, perforce, and a
  double for repositories with no VCS.
* `test/lib/` mirrors `lib/` with Minitest unit tests (`*_test.rb`).
* `test/integration/` holds specs (`*_spec.rb`) that run the real `rubycritic`
  binary in a subprocess.
* `test/samples/` holds fixtures whose scores and smells are asserted on.
  Do not edit, format, or "clean up" files under it.

Commands
--------

```
bundle exec rake            # test, spec, reek, rubocop, in that order
bundle exec rake test       # unit tests only (fast)
bundle exec rake spec       # integration specs (slow, spawns the binary)
bundle exec ruby -Ilib:test test/lib/rubycritic/some_test.rb
bundle exec mdl .           # markdown lint, also run in CI
```

Iterate with `rake test`, then run the full `rake` before opening a pull
request. CI runs the same tasks on MRI 3.2 through 4.0 and on JRuby 10.

Supported Rubies
----------------

* MRI 3.2 and newer (`required_ruby_version` in the gemspec).
* JRuby 10.0 and 10.1 are required CI targets, not best-effort.
* Guard JRuby-specific code with `defined?(JRUBY_VERSION)`. Do not compare
  `RUBY_ENGINE` or `RUBY_PLATFORM` to a string.
* Gem load order matters on JRuby. `test/test_helper.rb` loads Reek eagerly for
  a documented reason; read the comment before touching that block.
* Ruby 3.4 and newer parse with Prism, older rubies use `parser`. See
  `lib/rubycritic/analysers/helpers/parser.rb`.

Conventions
-----------

* RuboCop with `NewCops: enable` and a 120 column limit. Reek runs on `lib/`
  with the exclusions in `.reek.yml`. Both must be clean.
* Every file starts with `# frozen_string_literal: true`.
* Plain Ruby accessors and value objects. `virtus` was removed on purpose; do
  not add it or a similar dependency back.
* Adding a runtime dependency needs discussion in an issue first. Shrinking the
  dependency tree is a project goal.
* `Gemfile.lock` is ignored by git. Never commit it, and expect platform churn
  when switching between MRI and JRuby.
* Every pull request adds a `CHANGELOG.md` entry under `main (unreleased)`,
  below the four placeholder bullets, which stay as they are. Format is in
  [CONTRIBUTING.md](CONTRIBUTING.md#changelog-entry-format).

Before you start a large change
-------------------------------

If you are asked to build a feature, change behavior users depend on, or
restructure a module, check for an open issue that describes and accepts the
change. If there is none, stop and ask the person you are working with to file
one so the maintainers can weigh in. Do not spend effort on a large pull
request the maintainers have not agreed to.

Small bug fixes, test improvements, and documentation fixes do not need an
issue first.

Security
--------

RubyCritic runs on developer machines and in CI against untrusted repository
contents. A pull request must not introduce a new security issue or attack
vector, and security is part of every review. In particular:

* Everything rendered into the HTML report (source lines, paths, smell
  messages, method names) goes through `CGI.escapeHTML` or the existing
  template escaping. Never interpolate raw strings into HTML or JavaScript.
* Shell-outs to `git`, `hg`, and `p4` must escape every argument with
  `Shellwords` (`String#shellescape`). Never interpolate an unescaped path,
  branch name, or user option into a command string, and fix any existing
  call you touch that does.
* Configuration is read with `YAML.load_file`, which is safe by default on
  supported rubies. Do not switch to `unsafe_load` or add object
  deserialization.
* Do not read files outside the paths the user asked to analyze, and do not
  add network access.
* New runtime dependencies widen the supply chain of every CI pipeline that
  installs this gem. Prefer the standard library.

Before opening a pull request
-----------------------------

1. `bundle exec rake` passes locally, and `bundle exec mdl .` passes if you
   touched Markdown.
2. If your change touches gem loading, option parsing, or anything that
   behaves differently per Ruby, run the suite on JRuby as well as MRI.
3. The changelog entry is in place.
4. Commits will be squashed to one before merge, so write the pull request
   description as the commit message you want to survive.

A human reviews and takes responsibility for every change before it is
submitted. See the "Using AI Tools" section of
[CONTRIBUTING.md](CONTRIBUTING.md#using-ai-tools).
