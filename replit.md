# Mestre Serena - Chatbot de Metade Astral

## Visão Geral
Clone de chatbot estilo WhatsApp para consulta espiritual de "Metade Astral". Interface conversacional com animações de digitação, coleta progressiva de dados do usuário, e redirecionamento para checkout.

## Estrutura do Projeto

### Frontend (`client/`)
- **Pages**
  - `Chat.tsx` - Página principal com fluxo conversacional completo
  - `Checkout.tsx` - Página de finalização de compra
  
- **Components** (`client/src/components/chat/`)
  - `ChatMessage.tsx` - Bolhas de mensagem estilo WhatsApp
  - `TypingIndicator.tsx` - Indicador de digitação com 3 pontos animados
  - `AudioPlayer.tsx` - Player de áudio customizado
  - `VideoEmbed.tsx` - Embed de vídeos (YouTube)
  - `ButtonGroup.tsx` - Grupos de botões para seleções (signos, sim/não)
  - `CardSelector.tsx` - Seletor de cartas do tarot com multi-seleção
  - `InputField.tsx` - Campo de entrada com botão Enviar verde
  - `TestimonialGallery.tsx` - Galeria de depoimentos com imagens
  - `CTAButton.tsx` - Botão de Call-to-Action pulsante

- **Hooks**
  - `useTypingEffect.ts` - Hook para efeito de digitação caractere por caractere

### Backend (`server/`)
- `routes.ts` - Endpoints de API:
  - `POST /api/leads` - Salva dados do lead capturado
  - `GET /api/config/media` - Retorna configuração de URLs de mídia
- `storage.ts` - Sistema de armazenamento em memória (IStorage interface)

### Shared (`shared/`)
- `schema.ts` - Schemas Zod e tipos TypeScript para:
  - Mensagens do chat
  - Dados do lead (nome, signo, data nascimento, etc.)
  - Configuração de URLs de mídia (facilmente substituíveis)
  - Signos do zodíaco em português

## Fluxo Conversacional

1. **Boas-vindas** - Mensagem inicial com vídeo da Mestre Serena
2. **Coleta de Nome** - Input de texto
3. **Áudio de Boas-vindas** - Audio player
4. **Seleção de Signo** - 12 botões (Áries até Peixes)
5. **Data de Nascimento** - Input de data
6. **Quiromancia** - Imagem da mão + seleção de linhas profundas (1-4+)
7. **Status de Relacionamento** - Botões "Sim/Não"
8. **Áudios Explicativos** - Múltiplos players de áudio
9. **Nome do Parceiro** - Input de texto
10. **Seleção de Cartas** - Grid de 7 cartas, seleção de 3
11. **Análise de Cartas** - Áudios + mensagens
12. **Depoimentos** - Galeria de imagens de casais
13. **Oferta** - Apresentação do preço (R$ 39,90)
14. **Desenho da Alma Gêmea** - Imagem com blur
15. **CTA Final** - Botão que redireciona para /checkout

## Design System

### Cores (index.css)
- Background: `hsl(40 15% 95%)` - Bege claro estilo WhatsApp
- Mensagens Bot: `hsl(160 45% 85%)` - Verde água
- Mensagens Usuário: `hsl(0 0% 100%)` - Branco
- Primary (botões): `hsl(145 70% 45%)` - Verde vibrante
- Timestamps: `hsl(0 0% 60%)` - Cinza claro

### Tipografia
- Font System: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto
- Mensagens: 14-15px
- Botões: 14px medium weight
- Timestamps: 11px

### Animações
- Typing indicator: 3 dots com bounce staggered
- Message appearance: fade-in + slide-up (300ms)
- Auto-scroll suave para última mensagem
- CTA button: pulse animation

## Configuração de Mídia

Todas as URLs de mídia estão centralizadas em `shared/schema.ts` no objeto `defaultMediaConfig` e são servidas via API:

```typescript
{
  avatarUrl: string,
  welcomeVideoUrl: string,
  audioUrls: {
    welcome, afterBirthDate, beforeCards[], afterCards[], pricing, final
  },
  images: {
    handPalmistry, testimonials[], soulmateDrawing, tarotCards[]
  },
  checkoutUrl: string
}
```

**Como funciona**:
- Frontend busca configuração via `GET /api/config/media` no carregamento inicial
- Backend pode atualizar URLs dinamicamente via endpoint
- Fallback para `defaultMediaConfig` em caso de erro
- Loading state elegante enquanto busca configuração

**Para substituir URLs**: 
1. Edite `shared/schema.ts` e atualize `defaultMediaConfig`, OU
2. Use endpoint `POST /api/config/media` (futuro) para updates dinâmicos

## Dados Coletados

O chatbot coleta as seguintes informações do lead:
- Nome
- Signo
- Data de nascimento
- Número de linhas profundas (quiromancia)
- Status de relacionamento (tem parceiro ou não)
- Nome do parceiro (se aplicável)
- Cartas selecionadas (3 de 7)

**Armazenamento**:
- Dados salvos via `POST /api/leads` no momento do CTA final
- Storage in-memory com interface `IStorage` extensível
- Validação via Zod schemas para garantir integridade
- Query params também passados para checkout URL como backup

## Status do Projeto

✅ **Concluído** (22 de Outubro de 2025)

### Implementações Completas
- ✅ Interface completa estilo WhatsApp com animações
- ✅ Fluxo conversacional de 15 etapas
- ✅ Todos componentes de chat (ChatMessage, TypingIndicator, AudioPlayer, etc.)
- ✅ Backend API para leads e configuração de mídia
- ✅ Integração frontend-backend com estados de loading
- ✅ Validação de dados com Zod
- ✅ Sistema de configuração de mídia facilmente substituível
- ✅ Design system completo (cores, tipografia, animações)
- ✅ Responsividade mobile/desktop

### Melhorias Futuras
- [ ] Endpoint PUT/PATCH para atualizar configuração de mídia dinamicamente
- [ ] Dashboard administrativo para gerenciar leads
- [ ] Persistência de dados (migrar de in-memory para database)
- [ ] Testes automatizados E2E com Playwright
- [ ] Analytics de conversão por etapa do funil
- [ ] Variantes A/B de mensagens conversacionais

## Tecnologias

- **Frontend**: React, TypeScript, Tailwind CSS, Wouter (routing)
- **UI Components**: Shadcn/ui, Radix UI
- **Backend**: Express.js, Node.js
- **Validação**: Zod
- **Storage**: In-memory (MemStorage)

## Comandos

```bash
npm run dev          # Inicia servidor dev (frontend + backend)
npm run build        # Build de produção
```

## Notas Importantes

### Design Guidelines
- **Sem emojis**: Interface limpa, texto puro
- **Cores consistentes**: Verde água (#7DD4BA), branco, beige
- **Animações sutis**: Typing effects naturais (30-50ms/char)
- **Auto-scroll**: Sempre mostra última mensagem

### Arquitetura
- **Frontend-focused**: Máxima lógica no cliente
- **Backend mínimo**: Apenas persistência e configuração
- **Type-safe**: TypeScript + Zod em todo codebase
- **Componentes reutilizáveis**: Shadcn/ui + custom chat components

## Data de Última Atualização
22 de Outubro de 2025 - v1.0.0 Completo
