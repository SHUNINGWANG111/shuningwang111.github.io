# shuningwang111.github.io

Personal academic homepage of Shuning Wang, built with the
[Minimal Light](https://github.com/yaoyao-liu/minimal-light) Jekyll theme (MIT License).

## Where to edit

| What | File |
|---|---|
| Name, title, email, icon links (Scholar, GitHub, LinkedIn, CV) | `_config.yml` |
| About Me, Research Interests, News, Experience, Education, Awards | `index.md` |
| Publications and manuscripts | `_data/publications.yml` |
| Profile photo | replace `assets/img/avatar.png` |
| CV PDF | put it in `assets/files/` and set `cv_link` in `_config.yml` |

## Preview locally

```bash
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

Then open http://127.0.0.1:4000
