# FisgaRank — Plataforma de Torneios de Pesca Esportiva

Plataforma web **PWA** para gestão completa de torneios e rankings de pesca esportiva, contemplando inscrição de competidores, envio de capturas com validação por foto/vídeo, mesa de arbitragem auditável e ranking dinâmico por categoria.

## Perfis e Fluxos Principais

- **Pescador Competidor:** Acesso via smartphone (PWA instalável) para consultar a etapa ativa e a palavra-chave de validação, realizar inscrição, enviar capturas (foto com a isca + vídeo de medição na régua e soltura), acompanhar o parecer dos juízes e visualizar sua posição no ranking.
- **Árbitro / Fiscal:** Painel dedicado de validação (`/painel/admin/registros`) para analisar a fila de capturas pendentes, conferir critérios da categoria (boca no zero, régua legível, palavra-chave, espécie e tempo limite) e aprovar ou reprovar com justificativa auditável.
- **Organização / Administração:** Configuração flexível de etapas, regras, espécies, categorias e critérios de pontuação sem regras fixas (*hardcoded*).

## Arquitetura e Tecnologias

- **Front-end:** Next.js (App Router, TypeScript), Tailwind CSS e Lucide React.
- **Banco de Dados e Persistência:** Arquitetura *Local-First* com banco relacional SQL (`node:sqlite` em modo WAL) e esquema 100% compatível com **PostgreSQL / Supabase** (`@supabase/ssr`).
- **Infraestrutura e Deploy:** Suporte a containerização com **Docker / Docker Compose** e proxy reverso com **Caddy**.

## Como executar localmente

```bash
npm install
npm run dev
```

Acesse `http://localhost:3000` no navegador.
