# Roadmap Público — Finance OS

Acompanhe as entregas recentes e os próximos marcos planejados para o **[Finance OS](https://www.osfinance.com.br/)**. Sugestões são bem-vindas via [Issues](https://github.com/Finance-SOS/Finance-OS-Releases/issues/new/choose).

## ✅ Entregue na v3.0.x

- **Painel Ocean Teal Bento Grid:** cabeçalho atmosférico centralizado, 4 KPIs em vidro fosco com sparklines, medidor radial segmentado e evolução semestral.
- **Caixa ao Vivo & Carryover:** saldo real hoje contabilizando receitas no vencimento, liquidação automática, ajuste manual/automático e carryover de meses anteriores.
- **Assistente Financeiro 100% Local:** chat offline em português natural para consultas, simulação de compras, dicas e lançamentos por texto com cartão de revisão.
- **App Android Nativo (Capacitor 9):** bundle embarcado offline-first, Edge-to-Edge, SplashScreen sem flash, feedback háptico, IME nativo completo (Gboard) e Android Credential Manager.
- **Importação CSV/OFX & Pastas:** detecção de duplicadas, categorização por palavras-chave editáveis e seleção/criação de pastas na edição inline.
- **Tutorial Guiado de Primeiro Acesso:** tour interativo com spotlight sincronizado entre dispositivos.
- **Segurança & LGPD (40 controles):** AES-256-GCM, JWT `HS256` com `tokenVersion`, lockout atômico, exportação JSON e exclusão definitiva de conta.

## 🚧 Em Andamento

- **Distribuição Pública Automatizada de Releases:** espelhamento automático de cada nova versão SemVer e APK assinado neste repositório.
- **Monitoramento Público 24/7 (`Finance-OS-Status`):** verificação contínua de disponibilidade da API, Frontend e Digital Asset Links.
- **Central de Documentação (`Finance-OS-Docs`):** guias passo a passo de importação por banco, atalhos e uso offline.
- **Cobertura E2E Automatizada (`Finance-OS-E2E`):** validação contínua com Playwright em desktop e mobile.

## 🔮 Próximos Passos (Planejado)

- **Relatórios anuais comparativos** com exportação PDF aprimorada.
- **Widgets rápidos para tela inicial Android** (resumo de Caixa e próximo vencimento).
- **Orçamentos recorrentes por pasta/projeto** (ex.: controle dedicado de viagens ou reformas).
- **Publicação na Google Play Store** via `.aab` assinado gerado pelo pipeline.
