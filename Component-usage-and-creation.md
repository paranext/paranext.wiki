## Intentional component choices
For an easily understandable UI, we are trying to use few components, use them intentionally per purpose and consistently across the whole application.
We are striving to create only such components that would actually be used, according to the [YAGNI principle](https://en.wikipedia.org/wiki/You_aren't_gonna_need_it).

Understanding and applying the following concepts will enable your extension to integrate seamlessly into the Platform.Bible user experience.

## Recommended components
We offer a precurated list of components in [platform-bible-react](https://github.com/paranext/paranext-core/tree/main/lib/platform-bible-react) that are tested and used across Platform.Bible
- **Basic components**: A selection of the most simple components, mostly directly taken from [Shadcn/ui](https://ui.shadcn.com/)
- **Advanced components**: More complex components that are built based on basic components.
- **Shared editor component**: The [shared scripture editor](https://github.com/BiblioNexus-Foundation/scripture-editors/) that Platform uses is developed as a spearate project by multiple organisations. In Platform it is wrapped in the bundled extension `platform-scripture-editor`.

In case you encounter issues, please [report a bug](https://github.com/paranext/paranext-core/issues/new?assignees=&labels=bug&projects=&template=bug_report.md&title=) or [fork paranext-core](https://github.com/paranext/paranext-core/fork) and [create a PR](#process-for-modifying-or-creating-components) to fix them.
See [Principles for component development](#principles-for-component-development).

You may also use [#platform-help](https://discord.com/channels/1064938364597436416/1145777688875892906) to ask questions and watch [#platform-changes](https://discord.com/channels/1064938364597436416/1136038164818034849) for news and breaking changes.
We would love to stay in touch with you. ❤️

## Preview app for showcase and development
There is an unstyled component preview app to experiment with these components. This is a place to easily develop and test new components. We also put some example usages and layouts there, as well as quick guides around colors, styles and text direction. These may help to develop components that will behave well in many situations. Find a screenshot below.

In the future, we are planning to build a well formatted component documentation out of it that would still allow you to try out and develop components in there.

To launch the preview app locally, [clone paranext-core](https://github.com/paranext/paranext-core), run `npm ci` in the root folder, cd into `lib/platform-bible-react` and run `npm start`.

<img src="https://github.com/user-attachments/assets/a69b2380-2ff6-4b75-8ce0-09d8355dc74b" alt="Screenshot of the preview app" width="400">

## Theming
`platform-bible-react` components come with 2 themes: a default theme inherited from Shadcn and a Paratext Studio Style. Both offer a dark and light theme. You would only need to change the theme in case you are building a new app based on Platform. See [Principles for component development](#principles-for-component-development) for more information.

## Your requirements - decision tree

Where our `platform-bible-react` components do not satisfy your requirements:
1. Check if you can simplify or change the user interaction flow by using an existing component.
2. Check if an existing component could (and should) be enhanced with your required functionality; this will strengthen the component ecosystem.
    - for small changes, open a pull request and let's discuss it there;
    - for bigger changes, open a feature request issue to discuss your idea before you start to work on it.
3. If the above do not apply, use or create a component that is based on one or more `platform-bible-react` components, Shadcn or Radix.
4. If none of the above is possible, look for a component from a library that is freely licensed, well supported, documented, active and known (community and maintainers). This increases the chances of long-term supportability.

## Principles for component development
### Theming and Styles
We use [Tailwind](https://tailwindcss.com/) classes for styling (like Shadcn does) with a custom prefix `pr-`. There is a generic class `pr-twp` that will reset all styles and should therefore be added to the root of all components.

#### Theming
Components are **themeable**, so do not overwrite colors. When creating own components, adhere to the use of color variables per use case, e.g. use `pr-bg-card` for a card-like component to keep your components themeable as well. You will be able to test this in the preview app.

#### Text direction (rtl / ltr)
Components are ready to handle languages where text flows from _right to left_ or _left to right_. They do not only support the flow of the text, but also change the layout of the component as needed. You can try this in the preview app.
To accomplish this, do not use "left" and "right", properties, instead use [&rarr; logical properties](https://tailwindcss.com/docs/padding#using-logical-properties) like "start" and "end", e.g. `pr-ps-4` for a padding at the start (which is left for left-to-right layout / language).

### Process for modifying or creating components
- Adhere to the https://github.com/paranext/paranext/wiki/Code-Style-Guide.
- After creating or modifying components, add them to the respective page of the preview app.
- Build your changes: cd into `platform-bible-react` and run `npm run build`. Then check in the output files to the GitHub repository.
- Keep pull requests small; see https://github.com/paranext/paranext/wiki/Code-Review-Guide

### New component requirements
For a decision tree to see which components to use, modify or create, look [above](#your-requirements---decision-tree).

#### New shadcn components
 - To add new shadcn components: cd into `platform-bible-react` and run `npx shadcn@latest add ...`. Be cautious to only add what we really need. See [Intentional component choices](#intentional-component-choices). For shadcn components, do not modify the code (besides what prettier will do); if linting complains, please check with the team (e.g. as part of the PR review, we might want to change the code or disable the rule).
 - If you export a shadcn component directly from `platform-bible-react`: You need to add comments to each item that is exported that links to the relevant shadcn ui and radix ui pages, see [DropdownMenu](https://github.com/paranext/paranext-core/blob/main/lib/platform-bible-react/src/components/shadcn-ui/dropdown-menu.tsx) for an example of how to write your comments, and our [generated documentation](https://paranext.github.io/paranext-core/platform-bible-react/functions/DropdownMenu.html) to see how they render.
 - If you add a new shadcn component that contains a keyboard shortcut: Comment out the shortcut. Our UX team is not currently defining keyboard shortcuts, so by commenting it out we leave the shadcn defaults present for when they are ready to consider them. You can see the [Shadcn Sidebar](https://github.com/paranext/paranext-core/blob/065092dd6a85aeeb99f0cb8c53ebdddeb019b1c5/lib/platform-bible-react/src/components/shadcn-ui/sidebar.tsx#L27) for an example of commenting out the shortcut.

#### Updating shadcn components
The shadcn library does not perform frequent updates to the components. So we shouldn't have to pull updates from their library often.

 - When you have to update a component: Walk through the diff carefully. Shadcn does not merge, it just overwrites, so our changes (including linting) will show up as removed. 
 - To update a component: Use the command `npx shadcn@latest add component-name`. It will likely overwrite our changes to `tailwind.config.ts` as well as `index.css`. You will also get the option to overwrite or skip any components that rely or have any relation to the component you updated.
 - When you make changes in an existing shadcn component: Add a comment above the change with a thorough description that contains what you change and why you change it. Prefix this comment with "CUSTOM:" so that we can tell this was a comment/change from us that we want to persist.

#### Your new components
- Expose properties
  - If you are extending a single component, add its props as parameters to your component, spread them onto the original component with `{...props}`, add `className` as a parameter, and apply it to the base component (either directly or as second argument to the `cv`-function when you are adding classes to it).
  - If you are combining different components, at least expose an `id` property. You may want to think about which other properties of the original components you could expose to be useful.

#### Generated documentation
We re-build Typedoc documentation when changes are made to the main branch. You can build the documentation yourself by running `npm run build:docs` inside of `platform-bible-react`. When you run this command, it will print any warnings or errors that Typedoc finds. After you add or update a component, check these warnings to make sure none came from what you have added. [Check out our generated docs](https://paranext.github.io/paranext-core/).