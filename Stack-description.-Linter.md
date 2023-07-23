## Prettier or Eslint

We've selected pure `eslint`, because of the conflicts between code formator and code linter. Linter has more of functionality

## Self-written config

The initial config looked liked this.


We can reinvent the wheel and use fully-custom config, but it is a bad practice. Let's look at the comparison of the most common style-guides:

- google
- airbnb
- standard
- eslint

Comparison [link](https://npmtrends.com/eslint-config-airbnb-vs-eslint-config-airbnb-base-vs-eslint-config-google-vs-eslint-config-recommended-vs-eslint-config-standard-vs-standard). The statistics shows, that airbnb's one is the most popular. Let's apply it with the rules, we decided to be custom


The original `eslint-config-airbnb` also has rules related to the react, therefore `eslint-config-airbnb-base` was selected