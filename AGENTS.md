AGENTS.md
=========

Guidance for AI coding agents working in this repository. Read
[CONTRIBUTING.md](CONTRIBUTING.md) first; everything there applies to you. This
file adds what an agent needs that is not obvious from a quick look at the tree,
and the mistakes that cost reviewers the most time.

The person you work for is responsible for every change you make. They must be
able to explain it and answer review questions without you. Write code and text
they can read, check, and defend.

What RubyCritic is
------------------

RubyCritic wraps static analysis gems (Reek, Flay, Flog) and produces a code
quality report. It is run by developers and in CI, not in production.

Layout:

* `lib/rubycritic/analysers/`: one analyser per metric (churn, complexity,
  smells, duplication, coverage). Helpers live in `analysers/helpers/`.
* `lib/rubycritic/commands/`: the top-level commands (`default`, `compare`,
  `ci`, `help`, `version`).
* `lib/rubycritic/generators/`: report output (HTML, JSON, console, lint,
  text).
* `lib/rubycritic/cli/`: option parsing from argv and from `.rubycritic.yml`.
* `lib/rubycritic/source_control_systems/`: git, mercurial, perforce, and a
  double for repositories with no VCS.
* `test/lib/` mirrors `lib/` with Minitest unit tests (`*_test.rb`).
* `test/integration/` holds specs (`*_spec.rb`) that run the real `rubycritic`
  binary in a subprocess.
* `test/samples/` holds fixtures whose scores and smells are asserted on.

What this project does not use
------------------------------

Do not assume a generic Ruby project layout, and do not add tooling for one.

* No RSpec. Tests use Minitest with the spec DSL (`describe`, `it`, `_(x).must_equal`),
  which looks like RSpec but is not. `bundle exec rspec` does nothing here.
* No Cucumber or Aruba. The `features/` directory is gone; older blog posts and
  issues that mention it are out of date.
* No Rails, no database, no network access, no Docker setup, no Makefile.
* No `Gemfile.lock` in git. It is ignored on purpose.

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
* Ruby 3.3 and newer parse with Prism, older rubies use `parser`. See
  `lib/rubycritic/analysers/helpers/parser.rb`.
* Your local `Gemfile.lock` will churn between MRI and JRuby. If bundling fails after switching, delete it and run `bundle install` again.

Before you start a large change
-------------------------------

If you are asked to build a feature, change behavior users depend on, or
restructure a module, check for an open issue that describes and accepts the
change. If there is none, stop and ask the person you are working with to file
one so the maintainers can weigh in. Do not spend effort on a large pull
request the maintainers have not agreed to.

Small bug fixes, test improvements, and documentation fixes do not need an
issue first.

Writing code
------------

* RuboCop with `NewCops: enable` and a 120 column limit. Reek runs on `lib/`
  with the exclusions in `.reek.yml`. Both must be clean.
* Every `.rb` file starts with `# frozen_string_literal: true`.
* Plain Ruby accessors and value objects. `virtus` was removed on purpose; do
  not add it or a similar dependency back.
* Adding a runtime dependency needs discussion in an issue first. Shrinking the
  dependency tree is a project goal.
* Stay in scope. If you notice something else worth fixing, note it for the
  person you work for instead of fixing it in the same change.
* Do not reformat code that is not the point of the change. Keep diffs minimal
  and topical, so the reviewer can read the change in one pass.
* Write short comments that say what the code does now and why. Do not narrate
  what the code used to do, what you changed, or what you tried first. Do not
  add comment blocks that repeat what the code says.
* Every pull request adds a `CHANGELOG.md` entry under `main (unreleased)`,
  below the four placeholder bullets, which stay as they are. Format is in
  [CONTRIBUTING.md](CONTRIBUTING.md#changelog-entry-format).

Writing tests
-------------

Put the test next to the code it covers, not where it is easiest to add.

1. Logic in `lib/` gets a unit test in the matching path under `test/lib/`,
   using `describe` and `it`. Build inputs with the doubles in
   `test/analysers_test_helper.rb` and with Mocha stubs, not by running the
   whole tool.
2. An integration spec in `test/integration/` is only for behavior that can be
   seen from the command line: exit status, flags, output format, the Rake task.
   These specs spawn a subprocess and are slow, so do not use them to test a
   single method.
3. Analyser tests run Reek, Flog, or Flay against files in `test/samples/`.
   Do not edit, format, lint, or "clean up" existing sample files, and do not
   rename or move them. Their line numbers, churn, and scores are asserted on
   across many tests.
4. If you need a new fixture, add a new file under `test/samples/` with the
   smallest code that shows the behavior. Never change an existing one to fit
   a new test.
5. RuboCop skips `test/samples/` and Reek only scans `lib/`, on purpose. Do
   not add `rubocop:disable` comments to sample files, and do not add them to
   `.reek.yml`.

Find the cause of a failure before you change code to make it pass. Analyser
tests break after dependency bumps because Reek, Flog, or Flay changed a score
or a message. Decide first whether the new value is correct. If it is, update
the assertion and say why in the pull request. If it is not, fix the analyser
or the parser, not the test. Never loosen an assertion to make a suite green.

Security
--------

RubyCritic runs on developer machines and in CI against untrusted repository
contents. A pull request must not introduce a new security issue or attack
vector, and security is part of every review. In particular:

* Everything rendered into the HTML report (source lines, paths, smell
   messages, method names) must be wrapped in `CGI.escapeHTML`.
   The templates use plain `ERB.new`, which does not auto-escape `<%= %>`.
   Never interpolate raw strings into HTML or JavaScript.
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

Writing the pull request
------------------------

Reviewers read many pull requests, and long dense text slows them down.

* State what was wrong, what you changed, and how you tested it. Stop there.
* Match the length to the change. A two-line fix needs two or three sentences.
* Use plain words and short sentences. Do not invent terms.
* Do not claim things you have not checked. If you say a method escapes its
  input or a test covers a path, you must have read that code in this session.
  "Should work" and "probably" are signals to go verify, not to publish.
* If a score or report output changed, show the before and after values and
  say which dependency or code change caused it.
* List anything you noticed but did not fix, briefly, so a maintainer can
  decide whether to open an issue.
* Open the pull request as a draft if any work remains, and say when it is
  ready.
* Commits are squashed to one before merge, so write the description as the
  commit message you want to survive.

Before you commit
-----------------

1. Run `git status` and read the full diff. Remove anything you did not mean
   to change: `Gemfile.lock`, `tmp/`, generated reports, editor files,
   unrelated formatting.
2. `bundle exec rake` passes locally, and `bundle exec mdl .` passes if you
   touched Markdown.
3. If your change touches gem loading, option parsing, or anything that
   behaves differently per Ruby, run the suite on JRuby as well as MRI.
4. The changelog entry is in place.
5. When you address review comments, amend or drop the commits they apply to,
   so the history does not add code and then remove it.

See the "Using AI Tools" section of
[CONTRIBUTING.md](CONTRIBUTING.md#using-ai-tools) for what the project expects
from the person submitting your work.
