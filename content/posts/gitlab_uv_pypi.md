+++
title = 'Gitlab with Private Python Modules'
date = '2025-08-23'
draft = false
+++

A large part of my previous few weeks have been waylaid by the attempted integration of a python module from Repo A into Repo B. For completely reasonable business reasons, this python module cannot be public. This should be fine; Gitlab provides a private PyPI registry for each repo.

However, a combination of using the `uv` environment manager, supporting this build/integration in our CI pipelines, and poor documentation made this process unduly arduous. Here are the steps:

### Publishing the Module (Repo A)

First, configure Repo A to publish your private module to GitLab's PyPI registry. Add the following to your `.gitlab-ci.yml`:

```yaml
default:

stages:
  - build

build:
  stage: build
  variables:
    TWINE_USERNAME: gitlab-ci-token
    TWINE_PASSWORD: $CI_JOB_TOKEN
  script:
    - uv add hatch twine
    - uv run hatch build
    - uv run twine upload --repository-url ${CI_API_V4_URL}/projects/${CI_PROJECT_ID}/packages/pypi dist/*
  when: manual
  environment:
    name: production
  only:
    - main
```

Note that I presume a default image/runner that has access to `uv`. Otherwise, the final few lines of the build stage reflect using a protected deployment environment that can only be manually pushed to from main by certain users. Remove this if you want.

### Consuming the Module (Repo B)

In Repo B, first setup `.netrc` to contain a personal access token with `read_api` permissions. This should look  this:

```netrc
machine gitlab.com
login __token__
password [ACCESS_TOKEN]
```

The default location that applications look for this file is `~/.netrc`. However, I prefer to associate such tokens with the relevant repo. I create mine at the repo root and set the environment variable:

```bash
export NETRC=.netrc
```

Next, add the module via `uv` where `MODULE_NAME` and `PROJECT_ID` should be taken from Repo A.

```bash
uv add [MODULE_NAME] --index gitlab=https://gitlab.com/api/v4/projects/[PROJECT_ID]/packages/pypi/simple
```

If the install works, this will update your `pyproject.toml` file. Now to also integrate the module into the CI, you need to generate the `.netrc` as part of the pipeline prior to running `uv sync`.

### CI Integration

To integrate the module into your CI pipeline, you need to generate a `.netrc` file as part of the pipeline prior to running `uv sync`. Add the following to Repo B's `.gitlab-ci.yml`:

```yaml
default:

before_script:
  - echo "machine gitlab.com" > ~/.netrc
  - echo "login gitlab-ci-token" >> ~/.netrc
  - echo "password $CI_JOB_TOKEN" >> ~/.netrc
  - chmod 600 ~/.netrc
  - uv sync

stages:
  - ...
```

The above configuration may fail depending on Repo A's settings. If the repository is internal to your company, the `CI_JOB_TOKEN` will have enough permissions. If it's private, it won't. In that case, you need to set the relevant permissions in Repo A such that Repo B is whitelisted.