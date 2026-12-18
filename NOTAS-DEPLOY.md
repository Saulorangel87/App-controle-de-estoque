# Notas — Controle de Estoque

**Versão atual: v1.4.1** · Em produção: https://estoque.devsaulo.com.br · Licença MIT

## Stack
- Backend: Go (net/http puro), SQLite (modernc.org/sqlite), bcrypt + JWT
- Frontend: React 19 + Vite + react-router-dom, CSS puro (sem libs de UI), PWA instalável
- Deploy: Docker Compose (backend + frontend com nginx) no Oracle Cloud, via Cloudflare Tunnel

## Estrutura
```
App controle de estoque/
├── docker-compose.yml
├── Backend.Dockerfile
├── Frontend.Dockerfile
├── nginx.conf
├── .gitignore
├── LICENSE            → licença MIT
├── Backend/
│   ├── main.go
│   ├── config/       → chave JWT via variável de ambiente
│   ├── database/     → conexão SQLite + migração de colunas (DB_PATH configurável)
│   ├── models/
│   ├── handlers/      → auth (cadastro/login/recuperação de senha) + itens + notas_fiscais (importação NF-e)
│   └── middleware/    → autenticação JWT + rate limiting (ratelimit.go)
└── Frontend/
    ├── public/         → manifest.json, sw.js, ícones, robots.txt, llms.txt
    ├── src/api/         → cliente HTTP centralizado (URL via VITE_API_URL)
    ├── src/context/     → Auth + Theme
    ├── src/components/  → Footer, modais (item, retirar, confirmação, importar nota), tabela, filtros, cards
    ├── src/pages/       → Login, Dashboard
    └── src/utils/       → decodificação de JWT, perguntas de segurança
```

## Funcionalidades prontas
- Cadastro (usuário/senha + pergunta de segurança) e login com JWT
- Recuperação de senha via pergunta de segurança (fluxo de 2 passos)
- CRUD completo de itens: adicionar, listar, editar, excluir, retirar (baixa de estoque)
- Alerta de estoque baixo (quantidade ≤ estoque mínimo) com filtro dedicado
- Dashboard com cards de resumo (total, estoque baixo, localizações em uso)
- Busca por nome + filtro por localização (Despensa, Geladeira, Freezer, Armário)
- Tema claro/escuro com persistência em localStorage
- Nome da conta (2 primeiros nomes) exibido no cabeçalho, extraído do JWT
- Rodapé fixo com copyright, versão e links (LinkedIn, GitHub, email)
- **PWA instalável**: manifest.json + ícones + service worker — funciona como
  app de verdade no celular/desktop, não só atalho
- **Rate limiting** em login/cadastro/recuperação de senha: 5 tentativas com
  falha por IP a cada 5 min (sucesso nunca bloqueia); frontend mostra
  mensagem específica quando o bloqueio (HTTP 429) acontece
- **Modal de confirmação ao excluir item** (substitui o `window.confirm`
  nativo) — reduz exclusão acidental por toque no celular
- **Importação de nota fiscal (Fase 1 — XML da NF-e)**: upload do XML, tela
  de conferência (Encontrado/Novo item, com opção de associar manualmente),
  e confirmação que soma quantidade ou cadastra item novo em lote
- **Importação de nota fiscal (Fase 2 — QR Code da NFC-e)**: testada contra
  uma nota real do RJ e **desativada** — a consulta pública da SEFAZ-RJ exige
  reCAPTCHA v3 + proteção anti-bot corporativa (F5 Shape/Distributed Cloud
  Bot Defense), então não é seguro/confiável de automatizar via scraping
  server-side. O código (`services/nfce_scraper.go`, `LeitorQRCode.jsx`,
  fluxo de câmera/link no `ModalImportarNota.jsx`) ficou no projeto,
  desativado (`dominiosPermitidosNFCe` vazio + botão desabilitado no
  frontend), caso algum estado sem esse tipo de proteção seja avaliado no
  futuro. Upload de XML (Fase 1) continua sendo o único caminho funcional
- **Importação de nota fiscal (Fase 3 — OCR de foto/print)**: dois motores
  diferentes, escolhidos pelo usuário na tela de importação:
  - **Print da tela da SEFAZ** → Tesseract local (`services/ocr_nota.go`),
    de graça, sem dependência externa. Reconhece 3 formatos diferentes de
    nota/cupom (tela da SEFAZ, cupom de papel com "x preço", cupom com
    indicador de imposto), com rotação automática (0°/90°/180°/270°),
    múltiplos PSM em camadas, binarização Otsu e pareamento por janela de
    posição (tolera OCR "engolir" uma linha sem desalinhar os itens
    seguintes) — **testado em produção: funciona bem**
  - **Foto de cupom de papel físico** → OCR.space na nuvem
    (`services/ocr_cloud.go`) — precisa de `OCR_SPACE_API_KEY` no `.env`
    (grátis, sem cartão, ver `.env.example`); sem a chave, essa opção
    específica fica indisponível com mensagem clara, o resto do app
    continua funcionando normal. **Testado em produção pelo celular:
    resultado misto** — uma nota baixada da internet leu 100% certo, mas um
    cupom de papel fotografado só leu 5 de 10 itens, e em outro teste deu
    erro de rede ("Failed to fetch", provavelmente timeout do Cloudflare
    Tunnel na chamada externa à API) — ver "Pendências conhecidas"
  - Os dois caminhos reaproveitam o MESMO parser de texto
    (`interpretarTextoOCR`) — a diferença entre eles é só a qualidade do
    texto de entrada, não a lógica de extrair produtos dele
- Código comentado, com cuidados de acessibilidade (labels, foco visível,
  aria-live, aria-modal) e performance (sem fontes externas, sem libs de UI pesadas)

## SEO e status público (desde v1.1.0)
- App deixou de ser só uso pessoal — agora é público, com planos de publicação na Play Store
- `meta robots` mudou de `noindex` para `index, follow`
- `robots.txt` liberando rastreamento (antes bloqueava por engano — bug corrigido)
- `link rel="canonical"` apontando para o domínio de produção
- `llms.txt` criado seguindo a spec llmstxt.org (auditoria de Navegação Agêntica)
- PageSpeed Insights: Desempenho 98, Acessibilidade 95, Práticas recomendadas 100,
  SEO 100, Navegação agêntica 3/3 — todos os critérios no verde

## Deploy — concluído
- Domínios: `estoque.devsaulo.com.br` (frontend, porta 8092) e
  `estoque-api.devsaulo.com.br` (backend, porta 8090)
- O workflow descobre o IP IPv4 do Tailscale e define `APP_BIND_ADDRESS` antes
  do Compose; assim, as portas de aplicação ficam vinculadas à interface
  privada usada pelo Cloudflare Tunnel, e não a todas as interfaces da VPS.
- CORS, caminho do banco (`DB_PATH`) e URL da API (`VITE_API_URL`) configuráveis
  via variável de ambiente/build arg
- Banco SQLite persistido via volume Docker (`./data`), sobrevive a rebuilds
- Chave JWT de produção gerada separadamente da chave de desenvolvimento

## Atualização de segurança (v1.4.1, 17/12/2026)
- Dependências com alertas atualizadas, sem mudança de comportamento: Vite 6.4,
  react-router-dom 7.18.8 (versão fixa), pacotes do lockfile, `golang.org/x/net`
  e Go 1.26.12 (`go.mod`, `Backend.Dockerfile` e workflow).
- O `govulncheck` apontou falhas na biblioteca padrão do Go e em `x/net` que o
  Dependabot não mostrava; vale rodá-lo na mesma imagem `golang` do build.
- A VPS roda o deploy por `/usr/local/bin/deploy-apps-vps`, cópia do workflow.
- Voltar: reverter o merge e rodar o deploy de novo.

## Pendências conhecidas
- Publicação na Play Store (provavelmente via TWA — Trusted Web Activity —
  reaproveitando o manifest.json e o HTTPS já configurados)
- **Importação por QR Code (Fase 2)**: desativada por causa do captcha/anti-bot
  do RJ (ver "Funcionalidades prontas" acima). Só voltaria a fazer sentido
  investir nisso se outro estado (UF) relevante pro uso do app não tiver
  esse tipo de proteção na consulta pública — precisa avaliar antes de
  reativar `dominiosPermitidosNFCe`
- **Deploy em produção precisa de `OCR_SPACE_API_KEY`** configurada (ver
  Fase 3 acima) pra "foto de cupom de papel" funcionar — sem isso, essa
  opção específica fica indisponível (mas não quebra o resto do app)
- **"Failed to fetch" na foto de cupom de papel**: reproduzido tanto no
  celular quanto no Chrome desktop (Windows), então não é só rede móvel —
  aponta mais pro Cloudflare Tunnel ou pro tempo real de processamento do
  OCR.space. Diagnóstico até agora:
  - Timeout do cliente HTTP reduzido de 60s pra 25s, e o servidor Go
    passou a ter timeouts explícitos (antes usava o default do net/http,
    que é sem limite) — mitigação aplicada, ainda não confirmada como
    solução definitiva
  - `curl` direto da VM pro OCR.space respondeu em <1s → conectividade de
    saída da VM está OK, não é bloqueio de rede/firewall
  - Faltava log por requisição no handler `ImportarNotaFiscalPorFotoDePapel`
    pra saber se a chamada trava esperando o OCR.space ou se o Cloudflare
    corta antes disso — **adicionado nesta versão** (prefixo `[foto-papel]`
    nos logs, ver `docker logs estoque-backend`). Próximo passo: reproduzir
    o erro e ler esse log pra confirmar onde exatamente trava
- **Precisão do OCR.space em foto de cupom de papel real ainda inconsistente**
  (5 de 10 itens numa nota) — pode precisar de mais ajuste no
  pré-processamento de imagem específico pra esse provedor, ou aceitar que
  a tela de revisão é quem resolve o resto manualmente
- Avaliar se o rate limiting por IP (não por conta) causa fricção real no
  uso — hoje, várias contas na mesma rede/IP podem ser bloqueadas juntas se
  uma errar demais
