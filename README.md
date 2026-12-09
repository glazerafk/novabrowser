<p align="center">
  <img src="docs/capa.png" alt="Nova" width="100%">
</p>

<p align="center">
  <a href="https://github.com/glazerafk/novabrowser/releases/latest"><b>Baixar para Windows</b></a>
  &nbsp;·&nbsp; Português · English · Español
</p>

---

<p align="center">
  <img src="docs/pagina-inicial.png" alt="Página inicial do Nova" width="100%">
</p>

## Por que o Nova

- **Rápido.** Motor Chromium com aceleração por GPU, QUIC e downloads em paralelo. Abas paradas são descarregadas da memória.
- **Privado.** Bloqueio de anúncios e rastreadores integrado, DNS seguro (Quad9) e nenhum serviço do Google.
- **Seu.** Tema claro ou escuro, cor de destaque, abas no topo ou na lateral, página inicial com seus atalhos e sua imagem de fundo.
- **Sempre atualizado.** Atualiza sozinho em segundo plano, e dá para voltar para qualquer versão anterior em um clique.

<p align="center">
  <img src="docs/configuracoes.png" alt="Configurações" width="49%">
  <img src="docs/tema-claro.png" alt="Tema claro com abas verticais" width="49%">
</p>

## Instalar

1. Baixe o `Nova-Setup-x.y.z.exe` mais recente em [Releases](https://github.com/glazerafk/novabrowser/releases/latest).
2. Abra o instalador. Se o Windows mostrar “O Windows protegeu o computador”, clique em **Mais informações → Executar assim mesmo** (o instalador ainda não é assinado digitalmente).

## Atalhos

| | |
|---|---|
| Nova aba | `Ctrl` `T` |
| Reabrir aba fechada | `Ctrl` `Shift` `T` |
| Abas verticais | `Ctrl` `B` |
| Configurações | `Ctrl` `,` |
| Janela anônima | `Ctrl` `Shift` `N` |

## Desenvolvimento

```powershell
npm install
npm start          # abre o Nova
npm run dist       # gera o instalador em dist/
.\publicar.ps1     # publica a versão do package.json em Releases
```
