# busca-notas

Busca um termo em arquivos Markdown e mostra o arquivo, a linha e o trecho encontrado.

## Uso

Requer Node 18 ou superior.

```bash
node src/buscar.mjs <pasta> <termo>
```

Exemplo:

```bash
node src/buscar.mjs notas promise
```

```text
event-loop.md:5 Uma Promise representa um valor que ainda vai chegar.
```
