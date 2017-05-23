First, get familiar with Git, forks, and pull requests (PRs). Do you know the difference between Git and GitHub? If any of this is iffy for you, the following resources may help:

- https://help.github.com/articles/set-up-git/
- https://help.github.com/articles/working-with-forks/
- https://help.github.com/articles/about-pull-requests/

## How to propose a change to the website

1. Make a fork of the cubingusa/org repo if you have not already done so.
2. >>>install ruby, gem install bundler, bundle install, how to jekyll<<<
3. Create a PR with your changes.

## How to deploy a change

1. Merge your PR. [Travis](https://github.com/cubingusa/org/blob/master/.travis.yml) will take care of automatically building and deploying your changes to the [`gh-pages` branch](https://github.com/cubingusa/org/tree/gh-pages).