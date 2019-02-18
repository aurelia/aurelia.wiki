# Cheat Sheet / Specs

- [Application Startup](#application-startup)
- [Components](#components)
  - [Register a globally available custom element](#register-a-globally-available-custom-element)
  - [Register a locally available custom element](#register-a-locally-available-custom-element)
- Routing
  - Adding a Router
  - [Router Configuration](#router-configuration)
  - [Activation-Lifecycle](#activation-lifecycle)
  - Caching

# Application Startup

**Spec**: https://github.com/aurelia/aurelia/issues/397 <br />
**Status**: 📋 Discussion <br />
**Version**: 👌 0.3.0

To start an Aurelia application, create a `new Aurelia()` object with a target `host` and a root `component` and call `start()`.

```ts
import { DebugConfiguration } from '@aurelia/debug';
import { BasicConfiguration } from '@aurelia/jit-html-browser';
import { Aurelia } from '@aurelia/runtime';
import { ShellComponent } from './shell';

new Aurelia()
  .register(BasicConfiguration, DebugConfiguration)
  .app({ host: document.querySelector('body'), component: new ShellComponent() })
  .start();
```

# Components

## Register a globally available custom element

### Registering a single element

**Version**: 👌 0.3.0

To make a custom element globally available to your application, pass the custom element constructor to the `.register()` method on your Aurelia app.

```ts
import { CardCustomElement } from './components/card';

new Aurelia()
  .register(...)
  .register(<any>CardCustomElement)
  .app({ ... })
  .start();
```

### Register a set of elements

**Version**: 👌 0.3.0

If you have a package that exports all your custom elements, you can pass the entire package to the `.register()` method on your Aurelia app.

**src/components/index.ts**

```ts
export { CardCustomElement } from './card';
export { CollapseCustomElement } from './collapse';
```

**src/main.ts**

```ts
import * as Components from './components';

new Aurelia()
  .register(...)
  .register(<any>Components)
  .app({ ... })
  .start();
```

## Register a locally available custom element on your component

**Version**: 👌 0.3.0

To make a custom element available in your local component, pass the custom element constructor to the `dependencies` array in the `@customElement` decorator.

```ts
import CardCustomElement from './components/card';

@customElement({ name: 'body', template, dependencies: [<any>CardCustomElement] })
export class ShellComponent { }
```

## Register a locally available custom element in your template

**Spec**: https://github.com/aurelia/aurelia/issues/116 <br />
**Status**: 📋 Discussion <br />
**Version**: 🚫 0.3.0

# Routing

**Version**: 🚫 0.3.0

## Basic Example

To add a router to your application, just add a viewport to your application.

```
<template>
  <au-viewport></au-viewport>
</template>
```

## Router Configuration

**Spec**: https://github.com/aurelia/aurelia/issues/164 <br />
**Status**: 📋 Discussion

## Activation Lifecycle
## Caching

