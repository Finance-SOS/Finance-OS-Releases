<div align="center">
  <h1>Finance OS — Releases &amp; Comunidade</h1>

  <p><strong>Hub oficial de distribuição do aplicativo Android (.apk), verificação de integridade SHA-256, roadmap público e canal de feedback do <a href="https://www.osfinance.com.br/">Finance OS</a>.</strong></p>

  <p>
    <a href="https://github.com/Finance-SOS/Finance-OS-Releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/Finance-SOS/Finance-OS-Releases?style=for-the-badge&logo=android&logoColor=white&label=Última_Versão_Android&color=156773&labelColor=0D262E" alt="Última versão Android" />
    </a>
    &nbsp;
    <a href="https://github.com/Finance-SOS/Finance-OS-Releases/releases">
      <img src="https://img.shields.io/github/downloads/Finance-SOS/Finance-OS-Releases/total?style=for-the-badge&logo=github&logoColor=white&label=Downloads&color=059669&labelColor=0D262E" alt="Total de downloads" />
    </a>
    &nbsp;
    <a href="https://www.osfinance.com.br/">
      <img src="https://img.shields.io/badge/Acessar_Web-osfinance.com.br-22A3A6?style=for-the-badge&logo=google-chrome&logoColor=white&labelColor=0D262E" alt="Acessar Finance OS Web" />
    </a>
  </p>
</div>

---

## 📱 Baixar o Finance OS para Android (APK Oficial)

1. Acesse a **[Última Release publicada](https://github.com/Finance-SOS/Finance-OS-Releases/releases/latest)**.
2. Na seção **Assets**, baixe o arquivo `Financas-vX.Y.Z-release.apk` diretamente no seu celular Android.
3. Abra o arquivo baixado e confirme a instalação (caso o Android solicite permissão para instalar apps do navegador, autorize uma única vez).
4. **Atualizações futuras:** basta baixar o novo `.apk` e abrir — o Android exibirá **Atualizar**, preservando sua sessão e preferências sem precisar desinstalar.

### 🔐 Verificação de Integridade (`SHA256SUMS.txt`)

Toda release inclui o arquivo `SHA256SUMS.txt` gerado automaticamente no pipeline de build e validado por GitHub Actions. Para conferir o hash antes de instalar:

```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt

# Windows (PowerShell)
Get-FileHash .\Financas-v3.0.1-release.apk -Algorithm SHA256
```

### 🔑 Login com Gerenciador de Senhas do Google

O APK oficial conta com integração nativa ao **Android Credential Manager** + **Digital Asset Links** (`https://www.osfinance.com.br/.well-known/assetlinks.json`), sincronizando automaticamente suas credenciais salvas entre o navegador e o app Android.

---

## 🗺️ Roadmap & Feedback

- Confira o que já foi entregue e o que vem por aí em [`ROADMAP.md`](./ROADMAP.md).
- Encontrou um bug ou tem uma ideia de melhoria? **[Abra uma Issue](https://github.com/Finance-SOS/Finance-OS-Releases/issues/new/choose)**.
- **Vulnerabilidades de segurança:** **não abra issue pública** — siga a [Política de Segurança da organização](https://github.com/Finance-SOS/.github/blob/main/SECURITY.md).

---

## 🔗 Ecossistema Finance-SOS

| Recurso | Link |
| :--- | :--- |
| 🌐 **Aplicação Web & PWA** | [osfinance.com.br](https://www.osfinance.com.br/) |
| ✨ **Landing Page & Preview Interativo** | [finance-sos.github.io/Finance-OS-LP](https://finance-sos.github.io/Finance-OS-LP/) |
| 📚 **Central de Ajuda & Documentação** | [finance-sos.github.io/Finance-OS-Docs](https://finance-sos.github.io/Finance-OS-Docs/) |
| 📡 **Status dos Serviços (Uptime)** | [finance-sos.github.io/Finance-OS-Status](https://finance-sos.github.io/Finance-OS-Status/) |
