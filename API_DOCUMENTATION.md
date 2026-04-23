# Carousel API - Documentação Completa

## Visão Geral

API para criação automatizada de carrosséis para Instagram. Permite integração com sistemas externos (n8n, Make, WhatsApp bots, etc).

**Base URL:** `https://xxhixkptbggbjqdmebwc.supabase.co/functions/v1/carousel-api`

---

## Autenticação

Todas as requisições requerem dois headers:

```
X-API-Key: sk_carousel_xxxxxxxxxxxxxxxx
Authorization: Bearer <anon_jwt_token>
```

### Obter API Key

A API Key é criada no dashboard do usuário ou via endpoint `/create-api-key`.

### Anon JWT Token

Token público do Supabase (não expira):
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Inh4aGl4a3B0YmdnYmpxZG1lYndjIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NTIwODM3NDksImV4cCI6MjA2NzY1OTc0OX0.8sb083JKrFe8VeCsJ3IS0YyFTgO3PVw58Q3MURn-l0o
```

---

## Modalidades de Uso

| Modalidade | Descrição | Status |
|------------|-----------|--------|
| **Quick Create** | Briefing → Link do editor | ✅ Funcionando |
| **Full Auto** | Briefing → Carrossel completo com imagens | 🔜 Em desenvolvimento |
| **Step by Step** | Fluxo conversacional com aprovações | 🔜 Em desenvolvimento |

---

# Endpoints Funcionando

## 1. POST /quick-create ✅

Cria um carrossel completo a partir de um briefing. Retorna link para edição.

### Request

```bash
curl -X POST "https://xxhixkptbggbjqdmebwc.supabase.co/functions/v1/carousel-api/quick-create" \
  -H "X-API-Key: sk_carousel_xxxxxxxx" \
  -H "Authorization: Bearer <anon_jwt>" \
  -H "Content-Type: application/json" \
  -d '{
    "briefing": "5 dicas para aumentar engajamento no Instagram",
    "template_id": "6f8e6b97-a3d3-46dd-a72b-1e63701f2ab3"
  }'
```

### Parâmetros

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `briefing` | string | ✅ | Tema/ideia do carrossel |
| `template_id` | string | ❌ | ID do template (usa padrão do usuário se não informado) |

### Response (200 OK)

```json
{
  "success": true,
  "session_id": "uuid",
  "publication_id": "uuid",
  "edit_url": "https://conteudo.frankcosta.me/?carousel=uuid",
  "slides": {
    "slide1": { "slide1-texto1": "Texto do slide 1..." },
    "slide2": { "slide2-texto1": "Texto do slide 2..." }
  },
  "caption": "Legenda para o post...",
  "image_keywords": {
    "slide1": "engagement instagram",
    "slide2": "social media"
  }
}
```

### Uso

1. Chame o endpoint com o briefing
2. Abra o `edit_url` no navegador para editar/ajustar
3. Ou use os dados de `slides` para processamento adicional

---

## 2. POST /generate-hooks ✅

Gera 3 opções de gancho (hook) a partir do briefing. Usado no fluxo Step by Step.

### Request

```bash
curl -X POST "https://xxhixkptbggbjqdmebwc.supabase.co/functions/v1/carousel-api/generate-hooks" \
  -H "X-API-Key: sk_carousel_xxxxxxxx" \
  -H "Authorization: Bearer <anon_jwt>" \
  -H "Content-Type: application/json" \
  -d '{
    "briefing": "Como usar IA para criar conteúdo",
    "template_id": "6f8e6b97-a3d3-46dd-a72b-1e63701f2ab3"
  }'
```

### Response (200 OK)

```json
{
  "success": true,
  "session_id": "uuid",
  "hooks": [
    {
      "id": 1,
      "text": "A IA vai roubar seu emprego? Não, mas quem usa IA vai.",
      "style": "polêmico"
    },
    {
      "id": 2,
      "text": "Criei 30 posts em 1 hora usando essa ferramenta",
      "style": "resultado"
    },
    {
      "id": 3,
      "text": "O segredo que criadores de conteúdo não contam",
      "style": "curiosidade"
    }
  ]
}
```

### Próximo passo

Use o `session_id` e o `hook_id` escolhido para chamar `/generate-content`.

---

## 3. POST /generate-content ✅

Gera o conteúdo completo dos slides a partir do hook escolhido.

### Request

```bash
curl -X POST "https://xxhixkptbggbjqdmebwc.supabase.co/functions/v1/carousel-api/generate-content" \
  -H "X-API-Key: sk_carousel_xxxxxxxx" \
  -H "Authorization: Bearer <anon_jwt>" \
  -H "Content-Type: application/json" \
  -d '{
    "session_id": "uuid-da-sessao",
    "hook_id": 1
  }'
```

### Response (200 OK)

```json
{
  "success": true,
  "session_id": "uuid",
  "publication_id": "uuid",
  "content": {
    "slide1": { "slide1-texto1": "<b>A IA vai roubar</b><br/>seu emprego?" },
    "slide2": { "slide2-texto1": "Não, mas quem<br/><b>usa IA</b> vai." }
  },
  "caption": "Legenda do post...",
  "image_keywords": {
    "slide1": "artificial intelligence",
    "slide2": "productivity"
  }
}
```

### Próximo passo

Use o `session_id` para chamar `/generate-images`.

---

## 4. POST /generate-images ✅

Gera imagens para os slides usando IA.

### Request

```bash
curl -X POST "https://xxhixkptbggbjqdmebwc.supabase.co/functions/v1/carousel-api/generate-images" \
  -H "X-API-Key: sk_carousel_xxxxxxxx" \
  -H "Authorization: Bearer <anon_jwt>" \
  -H "Content-Type: application/json" \
  -d '{
    "session_id": "uuid-da-sessao"
  }'
```

### Parâmetros opcionais

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `slides` | array | Lista de slides para gerar imagens (ex: `["slide1", "slide3"]`) |
| `style` | string | Estilo das imagens (ex: `"realistic"`, `"illustration"`) |

### Response (200 OK)

```json
{
  "success": true,
  "session_id": "uuid",
  "images": {
    "slide1": "https://storage.url/image1.png",
    "slide2": "https://storage.url/image2.png",
    "slide3": "https://storage.url/image3.png"
  }
}
```

---

## 5. GET /templates ✅

Lista todos os templates disponíveis com thumbnails.

### Request

```bash
curl -X GET "https://xxhixkptbggbjqdmebwc.supabase.co/functions/v1/carousel-api/templates" \
  -H "X-API-Key: sk_carousel_xxxxxxxx" \
  -H "Authorization: Bearer <anon_jwt>"
```

### Response (200 OK)

```json
{
  "success": true,
  "templates": [
    {
      "id": "86a252f0-38ce-4579-be18-f8a6a10ddc6b",
      "name": "IMAGEM NO FUNDO",
      "description": "Template criado via Editor Nativo",
      "thumbnail_url": "https://storage.url/thumbnail.png",
      "category": "Personalizado",
      "slide_count": 6,
      "is_default": false
    }
  ],
  "default_template_id": null
}
```

---

## 6. GET /templates/:id ✅

Retorna detalhes de um template específico, incluindo estrutura dos slides.

### Request

```bash
curl -X GET "https://xxhixkptbggbjqdmebwc.supabase.co/functions/v1/carousel-api/templates/86a252f0-38ce-4579-be18-f8a6a10ddc6b" \
  -H "X-API-Key: sk_carousel_xxxxxxxx" \
  -H "Authorization: Bearer <anon_jwt>"
```

### Response (200 OK)

```json
{
  "success": true,
  "template": {
    "id": "86a252f0-38ce-4579-be18-f8a6a10ddc6b",
    "name": "IMAGEM NO FUNDO",
    "description": "Template criado via Editor Nativo",
    "thumbnail_url": "https://storage.url/thumbnail.png",
    "category": "Personalizado",
    "slide_count": 6,
    "slides": [
      {
        "slide_key": "slide1",
        "text_fields": [
          { "content_key": "slide1-texto1", "max_chars": 50 }
        ]
      }
    ]
  }
}ami
```

---

## 7. GET /status/:session_id ✅

Verifica o status de uma sessão de criação.

### Request

```bash
curl -X GET "https://xxhixkptbggbjqdmebwc.supabase.co/functions/v1/carousel-api/status/uuid-da-sessao" \
  -H "X-API-Key: sk_carousel_xxxxxxxx" \
  -H "Authorization: Bearer <anon_jwt>"
```

### Response (200 OK)

```json
{
  "success": true,
  "session_id": "uuid",
  "status": "ready",
  "publication_id": "uuid",
  "edit_url": "https://conteudo.frankcosta.me/?carousel=uuid",
  "created_at": "2026-01-12T23:00:00Z"
}
```

### Status possíveis

| Status | Descrição |
|--------|-----------|
| `pending` | Aguardando processamento |
| `hooks_generated` | Hooks gerados, aguardando escolha |
| `content_generated` | Conteúdo gerado, aguardando imagens |
| `ready` | Carrossel pronto |
| `error` | Erro no processamento |

---

# Endpoints Em Desenvolvimento

## 6. POST /full-create 🔜

Cria carrossel completo com texto E imagens automaticamente.

### Request (planejado)

```bash
curl -X POST "https://xxhixkptbggbjqdmebwc.supabase.co/functions/v1/carousel-api/full-create" \
  -H "X-API-Key: sk_carousel_xxxxxxxx" \
  -H "Authorization: Bearer <anon_jwt>" \
  -H "Content-Type: application/json" \
  -d '{
    "briefing": "5 dicas de produtividade",
    "template_id": "uuid",
    "generate_images": true,
    "image_style": "realistic"
  }'
```

### Response (planejado)

```json
{
  "success": true,
  "publication_id": "uuid",
  "edit_url": "https://conteudo.frankcosta.me/?carousel=uuid",
  "slides": { ... },
  "images": {
    "slide1": "https://storage.url/image1.png",
    "slide2": "https://storage.url/image2.png"
  },
  "download_url": "https://storage.url/carousel.zip"
}
```

---

## 7. GET /download/:publication_id 🔜

Baixa as imagens do carrossel em formato pronto para postar.

### Request (planejado)

```bash
curl -X GET "https://xxhixkptbggbjqdmebwc.supabase.co/functions/v1/carousel-api/download/uuid" \
  -H "X-API-Key: sk_carousel_xxxxxxxx" \
  -H "Authorization: Bearer <anon_jwt>"
```

### Response (planejado)

```json
{
  "success": true,
  "publication_id": "uuid",
  "images": [
    {
      "slide": 1,
      "url": "https://storage.url/slide1.png",
      "filename": "slide1.png"
    },
    {
      "slide": 2,
      "url": "https://storage.url/slide2.png",
      "filename": "slide2.png"
    }
  ],
  "zip_url": "https://storage.url/carousel-uuid.zip"
}
```

---

# Fluxos de Integração

## Fluxo 1: Quick Create (Automação Simples)

```
[Sistema Externo] 
    → POST /quick-create (briefing)
    ← { edit_url, slides }
    → Abre edit_url no navegador OU processa slides
```

**Ideal para:** n8n, Make, Zapier com edição manual final.

---

## Fluxo 2: Full Auto (Automação Total) 🔜

```
[Sistema Externo]
    → POST /full-create (briefing, generate_images: true)
    ← { edit_url, images[], download_url }
    → Baixa imagens e posta direto
```

**Ideal para:** Automação 100% sem intervenção humana.

---

## Fluxo 3: Step by Step (WhatsApp/Chatbot)

```
[WhatsApp Bot]
    → POST /generate-hooks (briefing)
    ← { hooks[] }
    → Mostra hooks para usuário escolher

[Usuário escolhe hook 2]
    → POST /generate-content (session_id, hook_id: 2)
    ← { content, caption }
    → Mostra roteiro para aprovação

[Usuário aprova]
    → POST /generate-images (session_id)
    ← { images[] }
    → GET /download/:id
    ← { images[], zip_url }
    → Envia imagens para usuário baixar
```

**Ideal para:** Chatbots, WhatsApp, Telegram com aprovação humana em cada etapa.

---

# Templates Disponíveis

Para listar templates disponíveis, consulte a tabela `carousel_templates` no Supabase.

**Template padrão:** `6f8e6b97-a3d3-46dd-a72b-1e63701f2ab3` (IMERSAO IA NA PRÁTICA)

---

# Códigos de Erro

| Código | Descrição |
|--------|-----------|
| 400 | Bad Request - Parâmetros inválidos |
| 401 | Unauthorized - API Key inválida ou expirada |
| 404 | Not Found - Sessão ou recurso não encontrado |
| 500 | Internal Error - Erro no servidor |

### Exemplo de erro

```json
{
  "success": false,
  "error": "Invalid API key format"
}
```

---

# Rate Limits

| Plano | Requisições/minuto | Carrosséis/dia |
|-------|-------------------|----------------|
| Free | 10 | 5 |
| Pro | 60 | 50 |
| Enterprise | Ilimitado | Ilimitado |

---

# Suporte

- **Dashboard:** https://conteudo.frankcosta.me
- **Email:** suporte@frankcosta.me

---

*Última atualização: Janeiro 2026*
