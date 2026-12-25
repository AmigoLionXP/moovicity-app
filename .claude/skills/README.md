# Skills do projeto

Skills de terceiros instaladas aqui para o Claude Code carregar automaticamente
neste repositório. Revisadas (licença + varredura de segurança) antes da instalação.

| Área | Skills | Origem | Licença |
|---|---|---|---|
| Vídeo | `remotion-*` (9) | github.com/remotion-dev/skills (oficial Remotion) | MIT* |
| Vídeo | `hyperframes`, `hyperframes-cli`, `media-use`, `slideshow`, `style-sampling` | github.com/heygen-com/hyperframes (oficial HeyGen) | Apache-2.0 |
| Marketing / vendas | `video`, `social`, `copywriting`, `copy-editing`, `ads`, `ad-creative`, `content-strategy`, `cro`, `launch`, `marketing-plan`, `marketing-psychology`, `offers`, `pricing`, `emails`, `cold-email`, `influencer-marketing`, `lead-magnets`, `sales-enablement`, `customer-research`, `product-marketing`, `analytics`, `ai-seo`, `aso` | github.com/coreyhaines31/marketingskills | MIT |
| Redes sociais | `*-sms` (14) | github.com/blacktwist/social-media-skills | MIT |
| Automação | `n8n-*`, `using-n8n-mcp-skills` (15) | github.com/czlonkowski/n8n-skills | MIT |
| Gestão de trabalho / equipes de agentes | `brainstorming`, `writing-plans`, `executing-plans`, `subagent-driven-development`, `dispatching-parallel-agents`, `systematic-debugging`, `verification-before-completion` | github.com/obra/superpowers | MIT |
| Comunicação de equipe | `internal-comms`, `doc-coauthoring` | github.com/anthropics/skills | Apache-2.0 / ver LICENSE |
| Sites e apps | `frontend-design`, `webapp-testing`, `web-artifacts-builder`, `theme-factory`, `skill-creator` | github.com/anthropics/skills | Apache-2.0 |
| Sites e apps | `web-design-guidelines`, `vercel-react-best-practices`, `vercel-composition-patterns`, `vercel-react-view-transitions`, `vercel-react-native-skills`, `deploy-to-vercel`, `vercel-optimize` | github.com/vercel-labs/agent-skills | MIT |

\* As skills são MIT, mas o próprio Remotion exige licença paga para empresas com mais de 3 pessoas.

Observações:
- `hyperframes`/`media-use` usam chaves opcionais (HEYGEN_API_KEY, GEMINI_API_KEY, ELEVENLABS_API_KEY) enviadas só aos próprios provedores.
- `deploy-to-vercel` pode publicar o código na Vercel; só use quando quiser fazer deploy.
- Arquivos de teste (`*.test.*`) foram removidos para reduzir tamanho.
