### Logs Emission

Este método é utilizado para visualizar logs emitido durante a utilização da biblioteca. Isto pode ser habilitado ou desabilitado através dos seguintes parâmetros:

*Parâmetro:*
- *level: string* - Este parâmetro deve ser defino com um dos três níveis de logs suportados pela biblioteca, os quais são:  **'warn'**, **'error'** or **'info'**.

```TypeScript
    logger(level: string): void
```