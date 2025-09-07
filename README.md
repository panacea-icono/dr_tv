<!-- PANACEA_ECOSYSTEM_HEADER -->
# dr_tv_GPT

> Parte del ecosistema Panacea | Icono SA. Hub: [Ton-telegram](https://github.com/panacea-icono/Ton-telegram)

- Organización: [@panacea-icono](https://github.com/panacea-icono)
- Documentación de repos: [/docs/REPOSITORIES.md](https://github.com/panacea-icono/Ton-telegram/tree/main/docs/REPOSITORIES.md)
- Estructura y submódulos: [/docs/REPOS-STRUCTURE.md](https://github.com/panacea-icono/Ton-telegram/tree/main/docs/REPOS-STRUCTURE.md)

# Dr TV - Ecosistema Panacea Icono

Repositorio modular que presenta y unifica todo el ecosistema de Panacea Icono, incluyendo el Chat SDK para interacciones inteligentes.

## Sobre el Ecosistema

Este repositorio actúa como el presentador principal del ecosistema Panacea Icono, integrando todas las funcionalidades y módulos de los demás repositorios del ecosistema.

## Características del Chat SDK

- [Next.js](https://nextjs.org) App Router
  - Enrutamiento avanzado para navegación fluida y rendimiento
  - React Server Components (RSCs) y Server Actions para renderizado del lado del servidor y mayor rendimiento
- [AI SDK](https://sdk.vercel.ai/docs)
  - API unificada para generar texto, objetos estructurados y llamadas de herramientas con LLMs
  - Hooks para construir interfaces de chat dinámicas y generativas
  - Soporta xAI (por defecto), OpenAI, Fireworks y otros proveedores de modelos
- [shadcn/ui](https://ui.shadcn.com)
  - Estilos con [Tailwind CSS](https://tailwindcss.com)
  - Componentes primitivos de [Radix UI](https://radix-ui.com) para accesibilidad y flexibilidad
- Persistencia de Datos
  - [Neon Serverless Postgres](https://vercel.com/marketplace/neon) para guardar historial de chat y datos de usuario
  - [Vercel Blob](https://vercel.com/storage/blob) para almacenamiento eficiente de archivos
- [Auth.js](https://authjs.dev)
  - Autenticación simple y segura

## Proveedores de Modelos

Esta plantilla utiliza el [Vercel AI Gateway](https://vercel.com/docs/ai-gateway) para acceder a múltiples modelos de IA a través de una interfaz unificada. La configuración por defecto incluye modelos [xAI](https://x.ai) (`grok-2-vision-1212`, `grok-3-mini-beta`) enrutados a través del gateway.

### Autenticación del AI Gateway

**Para despliegues de Vercel**: La autenticación se maneja automáticamente a través de tokens OIDC.

**Para despliegues no-Vercel**: Necesitas proporcionar una clave API del AI Gateway estableciendo la variable de entorno `AI_GATEWAY_API_KEY` en tu archivo `.env.local`.

Con el [AI SDK](https://ai-sdk.dev/docs/introduction), también puedes cambiar a proveedores directos de LLM como [OpenAI](https://openai.com), [Anthropic](https://anthropic.com), [Cohere](https://cohere.com/), y [muchos más](https://ai-sdk.dev/providers/ai-sdk-providers) con solo unas pocas líneas de código.

## Despliega tu Propia Instancia

Puedes desplegar tu propia versión del Next.js AI Chatbot en Vercel con un clic:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fvercel%2Fai-chatbot&env=AUTH_SECRET&envDescription=Learn+more+about+how+to+get+the+API+Keys+for+the+application&envLink=https%3A%2F%2Fgithub.com%2Fvercel%2Fai-chatbot%2Fblob%2Fmain%2F.env.example&demo-title=AI+Chatbot&demo-description=An+Open-Source+AI+Chatbot+Template+Built+With+Next.js+and+the+AI+SDK+by+Vercel.&demo-url=https%3A%2F%2Fchat.vercel.ai&products=%5B%7B%22type%22%3A%22integration%22%2C%22protocol%22%3A%22ai%22%2C%22productSlug%22%3A%22grok%22%2C%22integrationSlug%22%3A%22xai%22%7D%2C%7B%22type%22%3A%22integration%22%2C%22protocol%22%3A%22storage%22%2C%22productSlug%22%3A%22neon%22%2C%22integrationSlug%22%3A%22neon%22%7D%2C%7B%22type%22%3A%22integration%22%2C%22protocol%22%3A%22storage%22%2C%22productSlug%22%3A%22upstash-kv%22%2C%22integrationSlug%22%3A%22upstash%22%7D%2C%7B%22type%22%3A%22blob%22%7D%5D)

## Ejecutar Localmente

Necesitarás usar las variables de entorno [definidas en `.env.example`](.env.example) para ejecutar el Next.js AI Chatbot. Se recomienda usar [Vercel Environment Variables](https://vercel.com/docs/projects/environment-variables) para esto, pero un archivo `.env` es todo lo que es necesario.

> Nota: No debes hacer commit de tu archivo `.env` o expondrás secretos que permitirán a otros controlar el acceso a tus cuentas de varios proveedores de IA y autenticación.

1. Instala Vercel CLI: `npm i -g vercel`
2. Enlaza la instancia local con las cuentas de Vercel y GitHub (crea el directorio `.vercel`): `vercel link`
3. Descarga tus variables de entorno: `vercel env pull`

```bash
pnpm install
pnpm dev
```

Tu aplicación debería estar ejecutándose ahora en [localhost:3000](http://localhost:3000).

## Arquitectura del Ecosistema

Este repositorio sigue los principios de desarrollo de Panacea Icono:

- **Estructura por capas**: Entorno visual, lógica de negocio, integración web
- **Configuración segura**: Uso de archivos `.env` para todas las claves y tokens sensibles
- **Compatibilidad blockchain**: Preparado para integración con Algorand y contratos ASA
- **Flujos P2P**: Priorizando pagos sin custodia y reputación del usuario
- **Tokenización**: Soporte para tokenización de productos y servicios médicos

## Licencia

Este proyecto está bajo la licencia especificada en el archivo [LICENSE](LICENSE).