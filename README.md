# bff-admin

BFF del dashboard de administración ([front-admin-web](https://github.com/BoRR-Pizzeria/front-admin-web)), como Worker de Cloudflare.

**Estado: en construcción** — repo creado según la nomenclatura de [ADR-0005](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0005-nomenclatura-de-repositorios.md); todavía sin código.

## Contexto

Parte del sistema [BoRR Pizzería](https://github.com/BoRR-Pizzeria). La arquitectura, los flujos de negocio y las decisiones viven en la [documentación de la organización](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/README.md).

- Es un adaptador ([ADR-0003](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0003-un-bff-por-aplicacion.md)): autentica, llama a RPCs o vistas de Supabase reenviando el JWT y da forma a la respuesta. La lógica de dominio vive en RPCs ([ADR-0004](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0004-logica-de-dominio-en-rpcs.md)) y la autoridad de permisos es la RLS.
- Stack previsto: Cloudflare Workers.

## Licencia

Uso propio — todos los derechos reservados. Ver [LICENSE](./LICENSE).
