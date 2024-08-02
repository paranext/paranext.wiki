For an easily understandable UI, we are trying to use few components, use them intentionally per purpose and consistently across the whole application.
We are striving to create only such components that would actually be used, according to the [YAGNI principle](https://en.wikipedia.org/wiki/You_aren't_gonna_need_it).

Understanding and applying the following concepts, will enable your extension to integrate seamlessley into the Platform.Bible user experience.

## Recommended components
We offer a precurated list of components in [platform-bible-react](https://github.com/paranext/paranext-core/tree/main/lib/platform-bible-react), that are tested and used across Platform.Bible
- **Basic components**: A selection of the most simple components, mainly directly taken from [Shadcn/ui](https://ui.shadcn.com/)
- **Advanced components**: More complex components, that are built based on basic components.

In case you encounter issues, please [report a bug](https://github.com/paranext/paranext-core/issues/new?assignees=&labels=bug&projects=&template=bug_report.md&title=) or [fork paranext-core and create a PR](https://github.com/paranext/paranext-core/fork) to fix them.

You may as well use [#platform-help](https://discord.com/channels/1064938364597436416/1145777688875892906) to ask questions and watch [#platform-changes](https://discord.com/channels/1064938364597436416/1136038164818034849) for news and breaking changes.

### Preview app for showcase and development
There is an unstyled component preview app to experiment with those components. This is a place to easily develop and test new components. We also put some example usages and layouts there, as well as guides colors, styles and text direction. These may help to develop components that will behave well in many situations. Find a screenshot below.

In future we are planning to build a well formatted component documentation out of it, that would still allow you to try out and develop components in there.

To launch the preview app locally, [clone paranext-core](https://github.com/paranext/paranext-core), run `npm ci` in the root folder, cd into `lib/platform-bible-react` and run `npm run start`

## Theming
`platform-bible-react` components come with 2 themes: a default theme inherited from Shadcn and a Paratext Studio Style. Both offer a dark and light theme. You would only need to change the theme in case you are building a new app based on Platform. See _Principles for component development_ for more information.

## Your requirements

Where our `platform-bible-react` components do not satisfy your requirements:
1. Check if you can simplify or change the user interaction flow by using an existing component.
2. Check if an existing component could (and should) be enhanced with your required functionality - by this strengthening the component ecosystem.
    - for small changes, open a Pull request and let's discuss it there
    - for bigger changes, open a feature request issue to discuss your idea before you are starting to working on it
3. If the above do not apply, use or create a component that is based on a `platform-bible-react` component, Shadcn or Radix.
4. Only if this is not possible, look out for a component from a library that is: freely licensed, well supported, documented, active & known (community and maintainers). This increases the chances of long-term supportability.

## Principles for component development
TODO (unfinished wiki section)
- we use [Tailwind](https://tailwindcss.com/) classes for styling (like Shadcn does)
  - theming ready (do not overwrite colors)
  - rtl/ltr ready (do not use "left" and "right", properties, instead use "start" and "end")
- expose an id property and the props of the component you are extending
- adhere to the https://github.com/paranext/paranext/wiki/Code-Style-Guide
- file PRs, keep PRs small, check the https://github.com/paranext/paranext/wiki/Code-Review-Guide
- to add new shadcn components: cd into `platform-bible-react` and run `npx shadcn-ui@latest add ...`
- build your changes: cd into `platform-bible-react` and run `npm run build` + check them in

![grafik](https://github.com/user-attachments/assets/a69b2380-2ff6-4b75-8ce0-09d8355dc74b)
