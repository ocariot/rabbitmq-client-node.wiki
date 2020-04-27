The library has a method called **logger** that is used to enable the logs issued during its use.

The available parameters are:

- _level: string_ - Must be provided as one of the three log levels supported by the library, which are: **'warn'**, **'error'** or **'info'**.
- _moduleName: string_ - Module name. It's optional.

```TypeScript
    logger(level: string, moduleName?: string): void
```