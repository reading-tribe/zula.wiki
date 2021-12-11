# Language

Our frontend is written in Typescript, a superset of Javascript developed by Microsoft.

The [typescript handbook](https://www.typescriptlang.org/docs/handbook/intro.html) is a useful tool for typescript developers

# Storybook

We are making use of Storybook to communicate our design system. Our Storybook is deployed to Github Pages via a special branch called `gh-pages` and can be viewed [at this link](https://reading-tribe.github.io/zula)

To deploy new changes to the Storybook, follow these instructions:

Ensure you are in the `src/webapp` folder

    $ cd src/webapp

Build the new Storybook

    $ npm run build-storybook

Deploy the storybook

    $ npm run deploy-storybook

# Toolchain

The project was bootstrapped using the Create React App typescript template.

# Types

All backend Go structs relevant to the frontend are transpiled to typescript for use in the frontend.

# Navigation

React Router and React Router Bootstrap

# Compononents

We are currently using Bootstrap 5 & React-Bootstrap

# Form Rendering

We use JSONForms to define JSONSchema-based forms.