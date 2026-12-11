# @takuma-ru/auto-story-generator

![asg-thumbnail](https://auto-story-generator.takumaru.dev/asg-thumbnail-radius.png)

## Description
Automatic real-time story file generation from React, Vue, Angular and Lit component files

Project overview: [auto-story-generator on takumaru.dev](https://takumaru.dev/works/auto-story-generator)

## Getting Started
### 1. Install the package
```bash
npm i @takuma-ru/auto-story-generator
```

### 2. Add config
Add settings to main.ts in Storybook (`./storybook/main.ts`)

For `React`, `Vite`
```ts
import type { StorybookConfig } from "@storybook/react-vite";

import { mergeConfig } from "vite";

import autoStoryGenerator from "@takuma-ru/auto-story-generator";

const config: StorybookConfig = {
  viteFinal: async (config) =>
    mergeConfig(config, {
      plugins: [
        autoStoryGenerator.vite({
          preset: "react",
          imports: ["src/components/**/*.tsx"],
        }),
      ],
    }),
};

export default config;
```

## Supported Frameworks
> ✅: Supported<br>
> 🚧: Work in progress<br>
> ❌: Not supported<br>
> 📝: Not yet implemented<br>

| Framework | Supported |
| --------- | --------- |
| React     | ✅         |
| Vue       | 🚧         |
| Lit       | ✅         |
| Angular   | 🚧         |
| Svelte    | 📝         |
| Custom    | 📝         |