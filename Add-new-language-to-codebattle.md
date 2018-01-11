1. Write two tests `test/code_check/YOUR_LANG_SLUG/integration_test.exs`   like `test/code_check/ruby/integration_test.exs`
2. Update `priv/repo/seeds/langs.yml`
3. Create `Makefile` and `checker.YOUR_LANG_EXTENSION` in `checkers/YOUR_LANG_SLUG` like `checkers/ruby`
4. Create `Dockerfile` from alpine image of `YOUR_LANG` in `dockers/YOUR_LANG_SLUG` like `dockers/ruby/Dockerfile`
5. Add your lang to `assets/js/widgets/containers/Editor.jsx` for highlighting syntax 