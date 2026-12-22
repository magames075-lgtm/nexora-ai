# NEXORA AI

**Um agente. Uma conversa. Múltiplas inteligências.**
Plataforma de IA com agente central único (NEXORA CORE), chat, voz, memória, ferramentas e interface premium — feita para funcionar de verdade, sem simular IA.

## O que funciona hoje (testado)

### Modo local — sem chave, sem custo
Motor de regras/intenções em português que roda 100% no aparelho:
- Contas e porcentagem (“quanto é 15% de 240?” → 36)
- Planos em etapas (“monte um plano para criar um app de delivery”)
- Listas, resumos de texto colado ou de arquivo .txt/.md/.csv anexado
- Legendas, tradução de frases comuns, código-modelo, relógio/data
- Memória de preferências (“lembre que meu nome é …”), com ver/editar/apagar e ativar/desativar
- Pesquisa web real (abre a busca)
- A interface mostra claramente “Modo local (sem chave)”

### Modo conectado — sua chave, modelo real
Em ⚙️ Configurações, cole **sua** chave de API de um provedor:
- **Anthropic Claude** (`claude-sonnet-4-5`) — streaming + análise de imagem
- **OpenAI** (`gpt-4o-mini`) — streaming + análise de imagem
- **Google Gemini** (`gemini-2.0-flash`) — streaming + análise de imagem

A chave fica **só no seu aparelho** (localStorage), nunca no código, e a conversa vai direto do aparelho para o provedor. O contexto (últimas mensagens + memória) é enviado junto.

### Voz (NEXORA VOICE)
- Reconhecimento de fala (Web Speech API — Chrome/Edge/Android)
- Síntese de voz com escolha de voz, interrupção pelo botão ⏹
- Estados visuais: ouvindo / processando / respondendo
- Honesto: é conversa por turnos com interrupção, não full-duplex WebRTC (isso exige serviço de voz em tempo real pago)

### Interface e plataformas
- Premium nas cores do prompt: fundo `#0B0D17`, painéis `#121625`, roxo `#8B78FF`, ciano `#24B7D5`, texto `#F7F7FF`
- Responsiva mobile-first, histórico de conversas salvo, nova/apagar conversa
- **PWA instalável** (manifest + service worker): abra no Chrome do celular → “Adicionar à tela inicial”
- **Android**: projeto Capacitor + GitHub Actions gratuito compila o APK
- Planos Free/Pro/Business como tela informativa (sem cobrança — monetização exige gateway e conta comercial)

## Como rodar
- **Jeito rápido:** abra `nexora.html` no navegador (arquivo único).
- **Servidor local:** `npx serve www` e abra o endereço mostrado.
- **Celular:** publique a pasta `www/` (GitHub Pages grátis) e instale como PWA.

## Publicar no GitHub + compilar o APK (grátis)
1. Crie manualmente o repositório **`nexora-ai`** na conta **magames075-lgtm** (a integração não cria repositórios).
2. Suba o conteúdo desta pasta para o repositório.
3. O workflow `.github/workflows/android.yml` compila o APK automaticamente a cada push (ou em Actions → Build Android APK → Run workflow).
4. Baixe o artefato `nexora-apk` e instale `app-debug.apk` no Android.
5. Para a versão web: Settings → Pages → branch `main`, pasta `/www` (ou mova o conteúdo de `www/` para a raiz/`docs`).

## O que depende de credenciais/serviços (não fingido)
| Recurso | O que falta |
|---|---|
| IA generativa completa | Sua chave de API (Claude/OpenAI/Gemini) em Configurações |
| Voz full-duplex em tempo real | Serviço WebRTC de voz (pago) — hoje: turnos com interrupção |
| Backend multiusuário, login, banco | Servidor Node/PostgreSQL (hospedagem) — hoje: tudo local no aparelho |
| Pagamentos/assinaturas | Gateway (ex.: Kiwify/Hotmart/Stripe) + conta comercial |
| Painel administrativo | Entra junto com o backend |
| Play Store | Conta de desenvolvedor (US$ 25) |

## Estrutura
```
nexora-ai/
├── nexora.html              # arquivo único jogável
├── www/                     # app web/PWA (index.html, manifest, sw.js, icon.svg)
├── capacitor.config.json    # app Android (br.com.mvdesign.nexora)
├── package.json
└── .github/workflows/android.yml  # compila APK grátis
```

## Testes realizados
- Sintaxe do JavaScript validada com `node --check`
- Cérebro local testado em Node: porcentagem, conta, memória (guardar/lembrar/nome), plano, resumo, legenda, tradução, relógio, saudação personalizada e fallback honesto — todos passaram
- Adaptadores de API seguem as APIs oficiais com streaming SSE (não testados ao vivo: exigem chave do usuário)
