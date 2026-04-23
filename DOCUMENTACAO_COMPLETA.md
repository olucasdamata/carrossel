# Documentacao Completa - Sistema de Carrossel com IA

> Guia tecnico para mentoriados recriarem o projeto do zero.

---

## Indice

1. [Visao Geral](#1-visao-geral)
2. [Stack Tecnologica](#2-stack-tecnologica)
3. [Setup Inicial](#3-setup-inicial)
4. [Banco de Dados (Supabase)](#4-banco-de-dados-supabase)
5. [Autenticacao](#5-autenticacao)
6. [Edge Functions (Backend)](#6-edge-functions-backend)
7. [O Editor de Carrossel (Core)](#7-o-editor-de-carrossel-core)
8. [Sistema de Templates](#8-sistema-de-templates)
9. [Frontend - Fluxos Principais](#9-frontend---fluxos-principais)
10. [Servicos e Utilitarios](#10-servicos-e-utilitarios)
11. [Integracoes Externas](#11-integracoes-externas)
12. [Deploy e Infraestrutura](#12-deploy-e-infraestrutura)

---

## 1. Visao Geral

### O que e?
Uma plataforma SaaS para criacao automatizada de carrosseis de Instagram usando IA (Gemini). O usuario fornece um tema, URL ou texto e a plataforma:

1. Gera o roteiro completo (6+ slides) com IA
2. Busca/gera imagens automaticamente
3. Renderiza tudo em templates visuais editaveis
4. Permite editar texto e imagens no canvas
5. Exporta como ZIP, imagens individuais ou envia pro Canva

### Para quem?
Criadores de conteudo, social media managers, empreendedores digitais que precisam produzir carrosseis virais de forma rapida e consistente.

### Arquitetura Geral

```
┌─────────────────────────────────────────────────────────┐
│                    FRONTEND (React + Vite)                │
│                                                          │
│  ┌──────────┐  ┌───────────┐  ┌────────────────────┐   │
│  │ Template  │  │   Chat    │  │   Canvas Editor    │   │
│  │ Selector  │→ │ Generator │→ │   (Fabric.js)      │   │
│  └──────────┘  └───────────┘  └────────────────────┘   │
│       │              │               │                   │
│       └──────────────┼───────────────┘                   │
│                      │                                   │
└──────────────────────┼───────────────────────────────────┘
                       │ API Calls (JWT Auth)
┌──────────────────────┼───────────────────────────────────┐
│              SUPABASE (Backend)                            │
│                      │                                    │
│  ┌───────────────────┼────────────────────────────┐      │
│  │           Edge Functions (Deno)                 │      │
│  │                                                 │      │
│  │  openai-generate  │  content-ideas              │      │
│  │  fetch-news       │  url-scraper                │      │
│  │  hybrid-image     │  instagram-profile          │      │
│  │  generate-image   │  canva-api                  │      │
│  │  carousel-api     │  download-proxy             │      │
│  └─────────────────────────────────────────────────┘      │
│                                                           │
│  ┌─────────────┐  ┌──────────┐  ┌──────────────┐        │
│  │  PostgreSQL  │  │  Auth    │  │   Storage    │        │
│  │  (Tables)    │  │  (JWT)   │  │  (Imagens)   │        │
│  └─────────────┘  └──────────┘  └──────────────┘        │
└───────────────────────────────────────────────────────────┘
                       │
┌──────────────────────┼───────────────────────────────────┐
│            APIs EXTERNAS                                  │
│                                                           │
│  Gemini API  │  SerpAPI  │  YouTube API  │  ScrapeCreators│
│  (IA texto   │  (Busca   │  (Videos      │  (Scraping     │
│   + imagens) │   imagens)│   virais)     │   URLs)        │
└───────────────────────────────────────────────────────────┘
```

---

## 2. Stack Tecnologica

### Frontend
| Tecnologia | Uso |
|-----------|-----|
| React 18 | Framework principal |
| Vite | Build tool |
| TypeScript | Tipagem |
| Tailwind CSS | Estilizacao |
| shadcn/ui + Radix | Componentes UI |
| Fabric.js v6 | Editor de canvas |
| Zustand | State management |
| TanStack Query | Cache de dados |
| TipTap | Editor rich text |
| JSZip | Export ZIP |
| DOMPurify | Sanitizacao XSS |

### Backend
| Tecnologia | Uso |
|-----------|-----|
| Supabase | BaaS (auth, DB, storage, edge functions) |
| Deno | Runtime das edge functions |
| PostgreSQL | Banco de dados |
| Row Level Security | Isolamento de dados por usuario |

### APIs Externas
| API | Uso | Custo |
|-----|-----|-------|
| Gemini API | Geracao de texto e imagens | Gratis (cota) / Pago |
| SerpAPI | Busca de imagens Google | ~$0.001/query |
| YouTube Data API v3 | Videos virais | Gratis (cota 10k/dia) |
| ScrapeCreators | Scraping YouTube/Instagram | Por credito |
| Google News RSS | Noticias trending | Gratis |

---

## 3. Setup Inicial

### Contas Necessarias

1. **Supabase** (https://supabase.com) - Projeto novo
2. **Google AI Studio** (https://aistudio.google.com) - Chave Gemini API
3. **SerpAPI** (https://serpapi.com) - Chave para busca de imagens
4. **ScrapeCreators** (opcional) - Para scraping de URLs

### Variaveis de Ambiente

**Frontend (`.env`):**
```bash
VITE_SUPABASE_URL=https://SEU_PROJETO.supabase.co
VITE_SUPABASE_ANON_KEY=eyJ...sua_anon_key
```

**Supabase Edge Functions (Dashboard > Edge Functions > Secrets):**
```bash
GEMINI_API_KEY=sua_chave_gemini
SERPAPI_KEY=sua_chave_serpapi
YOUTUBE_API_KEY=sua_chave_youtube  # Opcional, para ideias
SCRAPE_CREATORS_API_KEY=sua_chave  # Opcional, para scraping
```

### Rodando Local

```bash
# 1. Clonar e instalar
git clone <repo>
cd carrossel
npm install

# 2. Criar .env com variaveis acima

# 3. Rodar
npm run dev
# Abre em http://localhost:8080
```

---

## 4. Banco de Dados (Supabase)

### Tabelas Principais

#### `user_settings` - Configuracoes do Usuario
```sql
CREATE TABLE user_settings (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL UNIQUE REFERENCES auth.users(id) ON DELETE CASCADE,

  -- Prompts de IA
  content_system_prompt TEXT,        -- Persona/tom do conteudo
  content_prompt_template TEXT,      -- Estrutura do carrossel
  style_instructions TEXT,           -- Instrucoes de estilo
  caption_prompt_template TEXT,      -- Como gerar legendas
  hook_strategy_prompt TEXT,         -- Estrategia de ganchos
  image_style_prompt TEXT,           -- Estilo das imagens IA

  -- Chaves API
  gemini_api_key TEXT,               -- Chave Gemini do usuario

  -- Instagram
  instagram_username TEXT,
  instagram_full_name TEXT,
  instagram_biography TEXT,
  instagram_profile_pic_url TEXT,
  instagram_followers_count INTEGER,
  instagram_is_verified BOOLEAN,
  instagram_last_updated TIMESTAMPTZ,
  instagram_publish_enabled BOOLEAN DEFAULT false,
  instagram_access_token TEXT,
  instagram_business_account_id TEXT,

  -- Canva
  canva_access_token TEXT,
  canva_refresh_token TEXT,
  canva_token_expires_at TIMESTAMPTZ,

  -- Preferencias
  use_ai_images BOOLEAN DEFAULT true,
  content_analysis JSONB,            -- Analise do perfil pelo Gemini

  -- Onboarding
  welcome_video_dismissed BOOLEAN,

  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- RLS
ALTER TABLE user_settings ENABLE ROW LEVEL SECURITY;
CREATE POLICY "users_own_settings" ON user_settings
  FOR ALL USING (auth.uid() = user_id);
```

#### `user_carousels` - Carrosseis Criados
```sql
CREATE TABLE user_carousels (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,

  -- Conteudo
  title TEXT NOT NULL,
  hook_text TEXT,                     -- Gancho do Slide 1
  caption TEXT,                       -- Legenda Instagram
  carousel_content JSONB NOT NULL,    -- Conteudo gerado pela IA
  carousel_text JSONB,                -- Texto por slide {slide1: {...}}
  carousel_fabric_json JSONB,         -- Array de slides Fabric.js (formato novo)
  generated_images JSONB,             -- URLs das imagens {slide1: "url"}
  rendered_slides JSONB,              -- URLs finais pos-export

  -- Metadata
  content_type TEXT DEFAULT 'carousel', -- carousel, reel, post, story
  status TEXT DEFAULT 'ready',          -- idea, in_progress, scheduled, ready, published, archived
  position INTEGER DEFAULT 0,          -- Ordem no Kanban
  tags TEXT[] DEFAULT '{}',
  metadata JSONB DEFAULT '{}',

  -- Template
  template_id UUID REFERENCES canva_templates(id),

  -- Canva
  canva_design_id TEXT,
  canva_design_url TEXT,

  -- Instagram
  instagram_media_id TEXT,
  instagram_permalink TEXT,
  published_to_instagram_at TIMESTAMPTZ,

  -- Agendamento
  scheduled_date TIMESTAMPTZ,
  published_date TIMESTAMPTZ,

  is_favorite BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- RLS
ALTER TABLE user_carousels ENABLE ROW LEVEL SECURITY;
CREATE POLICY "users_own_carousels" ON user_carousels
  FOR ALL USING (auth.uid() = user_id);

-- Indices
CREATE INDEX idx_user_carousels_user_id ON user_carousels(user_id);
CREATE INDEX idx_user_carousels_status ON user_carousels(user_id, status, position);
```

#### `canva_templates` - Templates de Carrossel
```sql
CREATE TABLE canva_templates (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,

  name TEXT NOT NULL,
  description TEXT,
  category TEXT,

  -- Canva Integration
  canva_template_id TEXT UNIQUE,
  embed_id TEXT,

  -- Visual
  preview_image_url TEXT,
  preview_thumbnail_url TEXT,

  -- Configuracao (CAMPO MAIS IMPORTANTE)
  template_config JSONB NOT NULL,

  -- Metadata
  tags TEXT[] DEFAULT '{}',
  search_style_suffix TEXT,
  is_active BOOLEAN DEFAULT true,
  is_premium BOOLEAN DEFAULT false,
  is_archived BOOLEAN DEFAULT false,
  is_public BOOLEAN DEFAULT false,

  -- Propriedade
  user_id UUID REFERENCES auth.users, -- NULL = template oficial
  usage_count INTEGER DEFAULT 0,
  last_used_at TIMESTAMPTZ,

  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Templates sao publicos para leitura
ALTER TABLE canva_templates ENABLE ROW LEVEL SECURITY;
CREATE POLICY "templates_public_read" ON canva_templates
  FOR SELECT USING (true);
```

#### `kanban_columns` - Colunas do Kanban
```sql
CREATE TABLE kanban_columns (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,            -- "Ideias", "Em Producao", etc
  slug TEXT NOT NULL,            -- idea, in_progress, scheduled, ready, published
  color TEXT DEFAULT '#6366f1',
  icon TEXT DEFAULT '📋',
  position INTEGER NOT NULL,
  is_system BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, slug)
);

-- Colunas padrao criadas automaticamente no signup:
-- 1. idea (💡 Ideias)
-- 2. in_progress (⚙️ Em Producao)
-- 3. scheduled (📅 Agendado)
-- 4. ready (✅ Pronto)
-- 5. published (🚀 Publicado)
```

#### `carousel_drafts` - Rascunhos Auto-Salvos
```sql
CREATE TABLE carousel_drafts (
  user_id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  data JSONB DEFAULT '{}',
  last_step TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### `content_ideas_cache` - Cache de Ideias IA
```sql
CREATE TABLE content_ideas_cache (
  user_id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  ideas JSONB NOT NULL DEFAULT '[]',
  sources_metadata JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  expires_at TIMESTAMPTZ DEFAULT (NOW() + INTERVAL '4 hours')
);
```

#### `content_idea_feedback` - Feedback sobre Ideias
```sql
CREATE TABLE content_idea_feedback (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  idea_hash TEXT NOT NULL,
  action TEXT NOT NULL CHECK (action IN ('approved', 'dismissed', 'generated')),
  idea_data JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### `user_feedback` - Feedback de Bugs/Sugestoes
```sql
CREATE TABLE user_feedback (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE SET NULL,
  type TEXT NOT NULL,          -- bug, suggestion, other
  description TEXT NOT NULL,
  screenshot_url TEXT,
  page_url TEXT,
  user_agent TEXT,
  status TEXT DEFAULT 'pending', -- pending, in_progress, resolved, dismissed
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### `usage_events` - Tracking de Custos IA
```sql
CREATE TABLE usage_events (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID NOT NULL,
  publication_id UUID,
  provider TEXT NOT NULL,           -- gemini, scrape_creators
  product TEXT NOT NULL,            -- text, image
  model TEXT,                       -- gemini-3-pro-preview, etc
  api_key_source TEXT NOT NULL,     -- platform, user
  action TEXT,
  request_id TEXT,
  usage_metadata_raw JSONB,
  usage JSONB,
  cost_platform_usd NUMERIC DEFAULT 0,
  cost_user_external_usd NUMERIC,
  billable_usd NUMERIC,
  metadata JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Diagrama de Relacoes

```
auth.users
  ├── user_settings (1:1)
  ├── user_carousels (1:N)
  │     └── canva_templates (N:1)
  ├── kanban_columns (1:N)
  ├── carousel_drafts (1:1)
  ├── content_ideas_cache (1:1)
  ├── content_idea_feedback (1:N)
  ├── user_feedback (1:N)
  └── usage_events (1:N)
```

---

## 5. Autenticacao

### Fluxo de Auth

```
1. Usuario acessa o app
2. AuthProvider verifica sessao existente (Supabase JWT)
3. Se nao logado → LoginForm (email + senha)
4. Supabase Auth gerencia JWT + refresh token
5. Apos login, busca profile (role, is_approved)
6. Se nao aprovado → tela ApprovalPending
7. Se aprovado → UserDashboardSimple
```

### AuthProvider (Context)

```typescript
interface AuthContextType {
  user: User | null;
  loading: boolean;
  role: string | null;       // 'admin' ou 'user'
  isAdmin: boolean;
  isApproved: boolean | null;
  signIn: (email, password) => Promise<void>;
  signUp: (email, password, metadata?) => Promise<void>;
  signOut: () => Promise<void>;
}
```

### Configuracao do Cliente Supabase

```typescript
// src/integrations/supabase/client.ts
const supabase = createClient(SUPABASE_URL, SUPABASE_ANON_KEY, {
  auth: {
    persistSession: true,       // Sessao persiste no localStorage
    autoRefreshToken: true,     // Refresh automatico do JWT
    storage: localStorage,
    lock: { acquireTimeout: 2000 }  // Previne deadlock
  }
});
```

---

## 6. Edge Functions (Backend)

### Seguranca Compartilhada (`_shared/security.ts`)

Todas as edge functions usam esse modulo com:
- **CORS**: Validacao de origem (localhost, producao, preview URLs)
- **Rate Limiting**: In-memory por usuario/IP
- **Auth**: Validacao JWT via Supabase
- **Logging**: Audit trail de eventos de seguranca

### 6.1 `openai-generate` - Geracao de Conteudo IA

**O que faz:** Gera roteiros de carrossel, ganchos virais, e conversa com o usuario via chat.

**Actions:**

| Action | Descricao |
|--------|-----------|
| `generate_content` | Gera carrossel completo (6 slides) a partir de titulo + conteudo |
| `generate_hooks` | Gera 3 opcoes de gancho viral para o Slide 1 |
| `refine_content` | Refina roteiro existente com feedback do usuario |
| `distribute_content` | Distribui texto livre nos campos do template |
| `chat_with_tools` | Chat conversacional com function calling (ganchos, roteiro, ajustes) |

**Fluxo do `chat_with_tools`:**
```
Usuario manda mensagem
  ↓
Gemini analisa intent com function calling
  ↓
┌── generate_hooks → Gera 3 ganchos virais
├── generate_script → Gera roteiro completo (apos aprovar gancho)
├── respond_text → Responde em texto (perguntas, sugestoes)
└── adjust_script → Edita roteiro pontualmente
```

**API:** Gemini (`gemini-3-pro-preview`)
**Rate Limit:** 20 req/min
**Env vars:** `GEMINI_API_KEY`

### 6.2 `content-ideas` - Ideias de Conteudo com IA

**O que faz:** Busca 4 fontes de dados e usa Gemini pra curar ideias personalizadas.

**Fluxo:**
```
1. Busca perfil do usuario (nicho, tom, audiencia)
2. Extrai keywords do nicho
3. Consulta em PARALELO:
   ├── Google News RSS (noticias do nicho)
   ├── YouTube Data API (videos virais 7 dias)
   ├── Google Trends via SerpAPI (termos em alta)
   └── SerpAPI Web Search (conteudo recente)
4. Gemini cruza tudo e gera 8-12 ideias personalizadas
5. Cache por 4 horas
```

**Output por ideia:**
```json
{
  "title": "Titulo da ideia",
  "hook": "Gancho do Slide 1",
  "angle": "Angulo/abordagem",
  "why_viral": "Por que tem potencial viral agora",
  "source_type": "news|youtube|trend|web",
  "source_title": "Fonte original",
  "difficulty": "easy|medium|hard",
  "estimated_saves": "alto|medio|baixo",
  "tags": ["tag1", "tag2"]
}
```

**Env vars:** `GEMINI_API_KEY`, `SERPAPI_KEY`, `YOUTUBE_API_KEY`

### 6.3 `fetch-news` - Busca de Noticias

**O que faz:** Busca noticias trending de NewsAPI + Google News RSS.

**Scoring:** Prioriza artigos com palavras-chave virais (viral, trend, IA, marketing, etc.)

**Output:** 16 noticias + 8 trending topics

### 6.4 `url-scraper` - Scraping de URLs

**O que faz:** Extrai texto de qualquer URL com deteccao inteligente.

| Tipo de URL | Metodo |
|-------------|--------|
| YouTube | ScrapeCreators (transcricao) |
| Instagram | ScrapeCreators (texto do reel/post) |
| Outros | Cheerio (parsing semantico HTML) |

**Output:** `{ title, content, description, author, image }`

### 6.5 `instagram-profile` - Analise de Perfil

**O que faz:** Analisa perfil do Instagram para extrair "DNA de comunicacao".

**Fluxo:**
```
1. Busca perfil via ScrapeCreators
2. Extrai 10 captions recentes
3. Busca 10 Reels recentes
4. Transcreve 3 Reels (audio → texto)
5. Salva foto de perfil no Storage
6. Gemini analisa TUDO e gera:
   - Categoria principal
   - Tom sugerido
   - Descricao do estilo
   - System prompt para "imitar" o criador
```

### 6.6 `hybrid-image-search` - Busca de Imagens

**O que faz:** Busca imagens via SerpAPI (Google Images).

**Input:** `{ query, count, filters }`
**Output:** Array de imagens com URL, thumbnail, titulo, dimensoes
**Filtro:** Minimo 800x600px
**Custo:** ~$0.01 por busca

### 6.7 `generate-image-ai` - Geracao de Imagem IA

**O que faz:** Gera imagens com Gemini baseado no conteudo do slide.

**Suporta:** Aspect ratios 1:1, 2:3, 3:4, 4:5, 9:16, 16:9, 21:9
**Rate Limit:** 10 req/min (operacao cara)

### 6.8 `carousel-api` - API Externa

**O que faz:** API publica para sistemas externos criarem carrosseis.

**Endpoints:**
- `POST /generate-hooks` - Gerar ganchos
- `POST /generate-content` - Gerar carrossel
- `POST /quick-create` - Briefing → carrossel (1 chamada)
- `GET /templates` - Listar templates

**Auth:** API key (`sk_carousel_*`)

### 6.9 `download-proxy` - Proxy de Download

**O que faz:** Proxy para imagens externas (bypass CORS).
**Cache:** 10 minutos

---

## 7. O Editor de Carrossel (Core)

> Esta e a parte mais importante do sistema. O editor e responsavel por transformar texto + imagens em slides visuais editaveis.

### 7.1 Visao Geral do Editor

O editor usa **Fabric.js v6** para renderizar e manipular slides de carrossel diretamente no navegador. Cada slide e um canvas independente com objetos (textos, imagens, formas) que podem ser editados.

```
Template Fabric.js → Hidratacao (merge com conteudo IA) → Canvas editavel → Export
```

### 7.2 Componentes do Editor

#### `CanvasEditor.tsx` - Editor Principal

O componente central que gerencia o canvas Fabric.js.

**Responsabilidades:**
- Carrega slides do template como JSON Fabric.js
- Renderiza cada slide em um canvas
- Permite edicao de texto inline (com TipTap)
- Permite mover/redimensionar objetos
- Suporta troca de imagens
- Historico undo/redo via `useCanvasHistory`
- Export para PNG/JPG

**Patch importante (scroll fix):**
```typescript
// Fabric.js cria um textarea escondido para edicao de texto.
// Sem esse patch, ele causa scroll indesejado na pagina.
if (typeof window !== 'undefined' && !(window as any).__fabricTextareaFixed) {
    (fabric.IText.prototype as any).initHiddenTextarea = function () {
        // Forca position: fixed no textarea escondido
    }
}
```

#### `EditableCarouselPreview.tsx` - Preview Editavel

Preview dos slides ANTES de abrir o canvas editor.

**Funcionalidades:**
- Grid de slides (2 colunas no desktop)
- Edicao de texto por slide via TipTap
- Regenerar imagem por slide
- Gerar imagem customizada (com referencia)
- Copiar legenda
- Botao "Criar Design" → abre CanvasEditor ou envia pro Canva

#### `RenderedCarouselViewer.tsx` - Visualizador Final

Exibe o carrossel finalizado com navegacao (setas).

#### `TiptapEditor.tsx` - Editor de Texto Rico

Editor WYSIWYG para editar texto dos slides.

**Toolbar:** Bold, Italic, Lista, Undo, Redo
**Output:** HTML (`<b>`, `<i>`, `<p>`, `<br>`, `<ul>`)

### 7.3 Estrutura de um Slide (Fabric.js)

Cada slide e um JSON compativel com Fabric.js v6:

```typescript
interface SlideJSON {
  version: "6.9.0",
  background?: string,        // Cor de fundo
  width: 1080,                // Padrao Instagram
  height: 1350,               // Padrao Instagram (retrato)
  objects: [
    // TEXTO
    {
      type: "textbox",
      text: "Titulo do Slide",
      left: 50,
      top: 200,
      width: 980,
      fontSize: 48,
      fontFamily: "Inter",
      fontWeight: "bold",
      fill: "#ffffff",
      textAlign: "center",

      // METADATA (nosso custom)
      data: {
        isVariable: true,              // ← CAMPO EDITAVEL PELA IA
        content_key: "slide1-titulo",  // ← CHAVE PARA MAPEAR CONTEUDO
        preserveFormatting: false
      }
    },

    // IMAGEM
    {
      type: "image",
      src: "https://placeholder.com/img.jpg",
      left: 0,
      top: 0,
      width: 1080,
      height: 675,

      data: {
        isVariable: true,
        content_key: "slide1-imagem1"
      }
    },

    // ELEMENTO FIXO (nao editavel)
    {
      type: "rect",
      left: 0,
      top: 0,
      width: 1080,
      height: 1350,
      fill: "rgba(0,0,0,0.3)",
      selectable: false,
      isFixed: true
    }
  ]
}
```

**Regra fundamental:** Objetos com `data.isVariable = true` sao editaveis. Os demais sao fixos.

### 7.4 Pipeline de Hidratacao (Merge Template + Conteudo)

Este e o processo mais critico do sistema: pegar o template vazio e preencher com o conteudo gerado pela IA.

```
┌─────────────────────────────────────────────────────────┐
│ 1. TEMPLATE SELECTION                                    │
│                                                          │
│ Usuario seleciona template                               │
│   ↓                                                      │
│ Carrega template_config.slides_json                      │
│ (Array de slides Fabric.js com placeholders)             │
└──────────────────────────┬──────────────────────────────┘
                           │
┌──────────────────────────┼──────────────────────────────┐
│ 2. GERACAO DE CONTEUDO                                   │
│                                                          │
│ IA gera carousel_text:                                   │
│ {                                                        │
│   "slide1": {                                            │
│     "slide1-titulo": "5 erros que todo...",              │
│     "slide1-subtitulo": "E como corrigir"                │
│   },                                                     │
│   "slide2": {                                            │
│     "slide2-titulo": "Erro #1",                          │
│     "slide2-texto1": "Detalhe do erro..."                │
│   },                                                     │
│   "caption": "Legenda do post...",                       │
│   "image_keywords": {                                    │
│     "slide1": "professional workspace",                  │
│     "slide2": "team meeting"                             │
│   }                                                      │
│ }                                                        │
└──────────────────────────┬──────────────────────────────┘
                           │
┌──────────────────────────┼──────────────────────────────┐
│ 3. BUSCA DE IMAGENS                                      │
│                                                          │
│ HybridImageService busca imagem pra cada slide:          │
│                                                          │
│ Se use_ai_images = true:                                 │
│   → Gemini gera imagem IA                                │
│ Senao:                                                   │
│   → SerpAPI busca no Google Images                       │
│                                                          │
│ Resultado: { slide1: "url", slide2: "url", ... }        │
└──────────────────────────┬──────────────────────────────┘
                           │
┌──────────────────────────┼──────────────────────────────┐
│ 4. HIDRATACAO (hydrateTemplate)          ← PASSO CHAVE  │
│                                                          │
│ Para CADA slide do template:                             │
│   Para CADA objeto com isVariable=true:                  │
│                                                          │
│   SE type=textbox:                                       │
│     1. Busca content_key no carousel_text                │
│     2. Converte HTML → texto + estilos Fabric.js         │
│        (<b>bold</b> → fontWeight: "bold" por caractere)  │
│     3. Aplica AUTOFIT (reduz fontSize se texto estoura)  │
│     4. Seta obj.text + obj.styles                        │
│                                                          │
│   SE type=image:                                         │
│     1. Busca URL da imagem gerada                        │
│     2. Troca obj.src                                     │
│     3. Trava geometria (preserva posicao/tamanho)        │
│                                                          │
│ Resultado: Slides Fabric.js COMPLETOS e prontos          │
└──────────────────────────┬──────────────────────────────┘
                           │
┌──────────────────────────┼──────────────────────────────┐
│ 5. RENDERIZACAO NO CANVAS                                │
│                                                          │
│ CanvasEditor carrega cada slide:                         │
│   canvas.loadFromJSON(hydratedSlide)                     │
│   canvas.renderAll()                                     │
│                                                          │
│ Usuario pode editar texto, mover objetos, trocar imagens │
└──────────────────────────┬──────────────────────────────┘
                           │
┌──────────────────────────┼──────────────────────────────┐
│ 6. EXPORT                                                │
│                                                          │
│ Opcao A: Download como ZIP                               │
│   canvas.toDataURL({ format: 'png', quality: 1 })       │
│   → Todas as PNGs → JSZip → carrossel-TIMESTAMP.zip     │
│                                                          │
│ Opcao B: Download sequencial                             │
│   Download individual com delay (ordena no iPhone)       │
│                                                          │
│ Opcao C: Enviar pro Canva                                │
│   buildAutofillData() → Templated.io API → Design URL   │
└─────────────────────────────────────────────────────────┘
```

### 7.5 Conversao de Texto HTML → Estilos Fabric.js

O Gemini retorna texto com tags HTML (`<b>`, `<i>`, `<br/>`). O Fabric.js precisa de estilos por caractere.

**Exemplo:**
```
Input da IA:  "<b>5 erros</b> que todo empreendedor comete"

Processamento:
1. Extrair texto puro: "5 erros que todo empreendedor comete"
2. Mapear estilos por posicao:
   - Caracteres 0-7 ("5 erros"): fontWeight = "bold"
   - Caracteres 8+: sem estilo (normal)

Resultado Fabric.js:
{
  text: "5 erros que todo empreendedor comete",
  styles: {
    0: {  // Linha 0
      0: { fontWeight: "bold" },  // '5'
      1: { fontWeight: "bold" },  // ' '
      2: { fontWeight: "bold" },  // 'e'
      3: { fontWeight: "bold" },  // 'r'
      4: { fontWeight: "bold" },  // 'r'
      5: { fontWeight: "bold" },  // 'o'
      6: { fontWeight: "bold" },  // 's'
      // 7+ sem estilo
    }
  }
}
```

**Tags suportadas:**
| Tag | Efeito Fabric.js |
|-----|-----------------|
| `<b>` / `<strong>` | `fontWeight: "bold"` |
| `<i>` / `<em>` | `fontStyle: "italic"` |
| `<br/>` | `\n` (quebra de linha) |
| `<p>` | `\n\n` (paragrafo) |

### 7.6 AUTOFIT - Ajuste Automatico de Fonte

Quando o texto gerado pela IA e muito longo para o campo, o sistema reduz automaticamente o `fontSize` para caber.

```
Logica:
1. Calcular altura estimada do texto com fontSize original
2. Se altura > limites do campo:
   - Reduzir fontSize em 2px
   - Recalcular
   - Repetir ate caber (minimo: 12px)
```

### 7.7 Sistema de Proxy de Imagens

Imagens externas podem ter problemas de CORS. O sistema usa proxy inteligente:

```
URL da imagem
  ↓
ALLOWLIST (sem proxy): Unsplash, Imgur, Pexels, Wikimedia
BLOCKLIST (sempre proxy): Instagram, TikTok, LinkedIn
  ↓
Se precisa proxy:
  → /functions/v1/download-proxy?url={encoded_url}
Se nao:
  → URL direta
```

### 7.8 Formatos de Export

**ZIP:**
```
carrossel-2026-02-20.zip
├── 01.jpg
├── 02.jpg
├── 03.jpg
├── 04.jpg
├── 05.jpg
├── 06.jpg
└── README.txt
```

**Canva (via Templated.io):**
```json
// Autofill data enviado
{
  "slide1-titulo": "5 erros que...",
  "slide1-imagem1": "https://img.com/foto.jpg",
  "avatar": "https://storage.com/profile.jpg",
  "username": "@frank"
}

// Retorno
{
  "edit_url": "https://canva.com/design/DAFxyz/edit",
  "view_url": "https://canva.com/design/DAFxyz/view"
}
```

---

## 8. Sistema de Templates

### 8.1 Estrutura do `template_config`

O campo mais importante de um template. Contem a definicao visual completa.

```typescript
{
  // Array de slides Fabric.js (o template visual)
  slides_json: [
    {
      version: "6.9.0",
      objects: [
        // Textbox editavel
        {
          type: "textbox",
          text: "Placeholder",
          data: {
            isVariable: true,
            content_key: "slide1-titulo",
          },
          fontSize: 48,
          fontFamily: "Inter",
          // ... posicao, estilo
        },
        // Imagem editavel
        {
          type: "image",
          data: {
            isVariable: true,
            content_key: "slide1-imagem1"
          }
        },
        // Elemento fixo (decoracao)
        {
          type: "rect",
          fill: "#000000",
          opacity: 0.5,
          selectable: false,
          isFixed: true
        }
      ]
    },
    // ... mais slides
  ],

  // Metadata extraido automaticamente
  slides: {
    slide1: {
      name: "Slide 1",
      fields: [
        {
          content_key: "slide1-titulo",
          type: "text",
          display_name: "Titulo",
          max_chars: 60
        },
        {
          content_key: "slide1-imagem1",
          type: "image",
          display_name: "Imagem"
        }
      ]
    },
    slide2: { ... }
  },

  total_slides: 6
}
```

### 8.2 Como Criar um Template

1. Montar o layout no CanvasEditor (ou importar de outro lugar)
2. Marcar objetos editaveis com `data.isVariable = true`
3. Dar `content_key` unico para cada campo (ex: `slide1-titulo`)
4. `templateMetadataExtractor.ts` extrai automaticamente os campos
5. Salvar na tabela `canva_templates`

### 8.3 Prompt Dinamico (como a IA sabe os limites)

O sistema gera o prompt da IA automaticamente baseado no template:

```
Template com 6 slides, cada um com titulo (max 60 chars) e texto (max 200 chars)
  ↓
generateDynamicPrompt() cria:

"SCHEMA OBRIGATORIO:
{
  "slide1": {
    "slide1-titulo": "CRITICAL: Keep under 60 chars.",
    "slide1-texto1": "CRITICAL: Keep under 200 chars."
  },
  "slide2": { ... }
}"
```

A IA ve os limites e respeita o tamanho de cada campo.

---

## 9. Frontend - Fluxos Principais

### 9.1 Roteamento

```
/ → UserDashboardSimple (hub principal)
/content-manager → ContentManagerView (Kanban)
/admin/* → Admin (se role=admin)
/convite/:code → Convite (signup com referral)
/reset-password → Reset de senha
```

### 9.2 Fluxo A: Primeiro Acesso

```
1. Usuario faz signup via LoginForm
2. AuthContext autentica via Supabase
3. Se falta Gemini key OU Instagram → OnboardingWizard
4. Escolhe arquetipo (Sabio, Heroi, Rebelde, Amigo)
5. Conecta Instagram (opcional)
6. Configura chave Gemini
7. Wizard salva tudo em user_settings
8. Redireciona pro Dashboard
```

### 9.3 Fluxo B: Criar Carrossel (Texto Livre)

```
1. Dashboard → Selecionar template
2. Escolher modo: "Texto Livre"
3. Digitar/colar conteudo
4. IA gera roteiro (6 slides) + legenda
5. IA busca/gera imagens pra cada slide
6. Preview mostra resultado
7. Editar texto/imagens se necessario
8. Abrir no Canvas Editor (Fabric.js)
9. Ajustar visualmente
10. Download como ZIP ou enviar pro Canva
```

### 9.4 Fluxo C: Criar Carrossel (URL)

```
1. Selecionar template
2. Colar URL (artigo, YouTube, Instagram Reel)
3. url-scraper extrai o conteudo
4. Mesmo fluxo do Texto Livre a partir do passo 4
```

### 9.5 Fluxo D: Chat Conversacional

```
1. Abre CarouselChatGenerator
2. Digita tema: "produtividade para empreendedores"
3. IA gera 3 opcoes de gancho viral
4. Escolhe: "gostei do 2"
5. IA gera roteiro completo
6. Pode pedir ajustes: "muda o slide 3 pra falar de..."
7. Quando satisfeito → "Usar este Carrossel"
8. Vai pro preview/editor
```

### 9.6 Fluxo E: Ideias de Conteudo IA

```
1. ContentManager → aba "Ideias IA"
2. Sistema busca 4 fontes (news, YouTube, trends, web)
3. Gemini gera 8-12 ideias personalizadas
4. Cada ideia mostra: gancho, angulo, por que e viral, fonte
5. Acoes:
   - "Salvar no Kanban" → cria como idea
   - "Gerar Agora" → vai direto pro chat generator
   - "Descartar" → feedback negativo
```

### 9.7 Fluxo F: Kanban Board

```
ContentManager com colunas:
  💡 Ideias → ⚙️ Em Producao → 📅 Agendado → ✅ Pronto → 🚀 Publicado

Drag & drop entre colunas
Click no card → painel de detalhes (editar titulo, gancho, legenda, tags)
Click em "Editar" → abre no editor de carrossel
```

### 9.8 Componentes Principais

```
App.tsx
├── AuthProvider
│   └── Router
│       ├── UserDashboardSimple (principal)
│       │   ├── OnboardingWizard (1o acesso)
│       │   ├── TemplateSelector
│       │   ├── ContentInputSelector (url/text/script)
│       │   ├── CarouselChatGenerator (chat IA)
│       │   ├── EditableCarouselPreview
│       │   ├── CanvasEditor (Fabric.js)
│       │   ├── RenderedCarouselViewer
│       │   └── SettingsPage
│       │
│       ├── ContentManagerView
│       │   ├── KanbanBoard
│       │   │   ├── ContentCard (draggable)
│       │   │   └── ContentDetailPanel
│       │   ├── IdeasPanel (Ideias IA)
│       │   └── NewIdeaDialog
│       │
│       └── Admin (role=admin)
│           ├── AdminDashboard
│           ├── UserListView
│           └── FeedbackAdminView
```

---

## 10. Servicos e Utilitarios

### 10.1 Servicos (`src/services/`)

| Servico | O que faz |
|---------|-----------|
| `openai.ts` | Wrapper para chamar edge functions de geracao IA |
| `hybridImageService.ts` | Busca imagens (Gemini IA ou SerpAPI) |
| `carouselHistory.ts` | Salvar/carregar carrosseis do banco |
| `zipDownloadService.ts` | Export como ZIP ou download sequencial |
| `imageOptimizer.ts` | Converte Base64 → URL Supabase Storage |
| `thumbnailGenerator.ts` | Gera thumbnails de templates |
| `canva.ts` | API Canva (upload, autofill) |
| `canvaApi.ts` | API Canva alto nivel (Templated.io) |
| `canvaAuth.ts` | OAuth PKCE do Canva |

### 10.2 Utilitarios (`src/utils/`)

| Utilitario | O que faz |
|-----------|-----------|
| `templateManager.ts` | Carregar templates, hidratar, gerar prompts |
| `templateMetadataExtractor.ts` | Extrair campos editaveis do Fabric.js |
| `canvasIntegration.ts` | Merge conteudo IA no template |
| `inputDetector.ts` | Detectar tipo de input (URL, texto, script) |
| `legacyConverter.ts` | Converter formato antigo → novo |
| `sanitize.ts` | Protecao XSS com DOMPurify |
| `geminiErrorHandler.ts` | Traduzir erros Gemini para mensagens claras |
| `logger.ts` | Logging condicional (dev vs prod) |

### 10.3 State Management (Zustand)

```typescript
// src/store/contentStore.ts
interface ContentStore {
  contents: ContentItem[];
  columns: KanbanColumn[];
  selectedContent: ContentItem | null;
  view: 'kanban' | 'calendar' | 'list' | 'ideas';

  loadContents(): Promise<void>;
  loadColumns(): Promise<void>;
  moveContent(id, newStatus, position): Promise<void>;
  updateContent(id, updates): Promise<void>;
  deleteContent(id): Promise<void>;
  createContent(data): Promise<ContentItem>;
}
```

### 10.4 Hooks Customizados

| Hook | O que faz |
|------|-----------|
| `useDraftPersistence` | Auto-salva rascunho (localStorage + Supabase) |
| `useContentIdeas` | Busca/gerencia ideias de conteudo IA |
| `useCanvasHistory` | Undo/redo no editor Fabric.js |
| `useInstagramPublish` | Publicar carrossel no Instagram |
| `useCanvaAuth` | Gerenciar OAuth do Canva |

---

## 11. Integracoes Externas

### 11.1 Gemini API

**Uso principal:** Geracao de texto (roteiros) e imagens

**Modelos usados:**
- `gemini-3-pro-preview` - Geracao de conteudo (texto)
- `gemini-2.0-flash` - Curadoria de ideias (mais rapido/barato)
- `gemini-2-pro` - Geracao de imagens

**Configuracao:**
```
Endpoint: https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent
Auth: ?key={API_KEY}
Response: application/json (responseMimeType)
```

**Custo estimado:**
- Texto: ~$0.005 por geracao
- Imagem: ~$0.04 por imagem

### 11.2 SerpAPI

**Usos:**
- Google Images (busca de imagens)
- Google Trends (termos em alta)
- Web Search (conteudo recente)

**Custo:** ~$0.001 por query

### 11.3 YouTube Data API v3

**Uso:** Buscar videos virais no nicho do usuario

**Endpoint:** `https://www.googleapis.com/youtube/v3/search`
**Cota:** 10k requests/dia (gratis)

### 11.4 ScrapeCreators

**Usos:**
- Transcricao de videos YouTube
- Texto de Instagram Reels/Posts
- Dados de perfil Instagram

### 11.5 Google News RSS

**Uso:** Noticias trending (gratis, sem API key)

**Feed:** `https://news.google.com/rss/search?q={keywords}&hl=pt-BR&gl=BR`

---

## 12. Deploy e Infraestrutura

### 12.1 Frontend (Netlify)

```toml
# netlify.toml
[build]
  command = "npm run build"
  publish = "dist"

[build.environment]
  NODE_VERSION = "18"

# SPA routing
[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

# Security headers
[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-XSS-Protection = "1; mode=block"

# Cache estatico (1 ano)
[[headers]]
  for = "/assets/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
```

### 12.2 Backend (Supabase)

**Deploy de Edge Functions:**
```bash
# Com Docker instalado:
supabase functions deploy nome-da-funcao --project-ref SEU_REF

# Sem Docker:
supabase functions deploy nome-da-funcao --project-ref SEU_REF --use-api
```

**Secrets (variaveis de ambiente):**
```bash
supabase secrets set GEMINI_API_KEY=xxx --project-ref SEU_REF
supabase secrets set SERPAPI_KEY=xxx --project-ref SEU_REF
```

### 12.3 Checklist de Deploy

- [ ] Criar projeto Supabase
- [ ] Rodar todas as migrations SQL
- [ ] Configurar secrets das edge functions
- [ ] Fazer deploy de todas as edge functions
- [ ] Criar .env com VITE_SUPABASE_URL e VITE_SUPABASE_ANON_KEY
- [ ] Fazer build: `npm run build`
- [ ] Deploy no Netlify/Vercel
- [ ] Configurar dominio custom (se necessario)
- [ ] Adicionar dominio no ALLOWED_ORIGINS do `_shared/security.ts`
- [ ] Testar fluxo completo (login → template → gerar → editar → download)

---

## Apendice: Tratamento de Erros do Gemini

O sistema traduz erros da API Gemini para mensagens claras:

| Erro | Codigo | Mensagem ao Usuario |
|------|--------|-------------------|
| 503 Overloaded | `GEMINI_OVERLOADED` | "A API do Gemini esta sobrecarregada. Nao e problema da ferramenta." |
| 429 Rate Limit | `GEMINI_RATE_LIMIT` | "Limite de requisicoes atingido. Ative o faturamento no Google AI Studio." |
| 401/403 Auth | `GEMINI_INVALID_KEY` | "Chave API invalida ou expirada." |
| 402 Billing | `GEMINI_BILLING_REQUIRED` | "Faturamento nao ativo. Ative no Google AI Studio." |
| 500/502 Server | `GEMINI_INTERNAL_ERROR` | "Gemini com instabilidade temporaria." |
| Timeout | `GEMINI_TIMEOUT` | "Tempo esgotado. Tente novamente." |
| Network | `NETWORK_ERROR` | "Nao foi possivel conectar ao servidor." |

---

> **Nota:** Esta documentacao cobre a arquitetura completa do sistema. Para detalhes de implementacao especificos, consulte o codigo-fonte diretamente.
