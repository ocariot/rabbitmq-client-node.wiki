### Logs Emission

This method is used to enable logs issued when using the library. The following section describes the available parameters.

*Parameters:*
- *level: string* - This parameter must be provided with one of the three levels of logs supported by the library, which are: **'warn'**, **'error'** or **'info'**.
- *moduleName: string* - Module name. It's optional.

```TypeScript
    logger(level: string): void
```