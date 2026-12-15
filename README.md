# Market POS

Sistema de ponto de venda (PDV) para desktop, em uso diário em um mini mercado familiar.

Antes dele, o mercado pesava os produtos na balança, somava tudo na calculadora e não guardava registro das vendas. Com o Market POS, o caixa lê o peso direto da balança, emite o recibo na impressora térmica e cada venda fica salva, o que permite acompanhar o faturamento, o ticket médio e os produtos mais vendidos.

Feito com Electron, React, TypeScript e SQLite. Roda em uma única máquina, sem servidor, e funciona sem internet.

## Funcionalidades

- **Venda no caixa:** busca de produtos, itens por unidade ou por peso, cancelamento de venda e pagamento em dinheiro com cálculo de troco. Tudo pode ser feito pelo teclado (veja os atalhos abaixo).
- **Balança integrada:** leitura do peso de uma balança Toledo Prix 3 pela porta serial.
- **Recibo impresso:** impressão em impressoras térmicas ESC/POS, por USB ou pela rede.
- **Catálogo e estoque:** cadastro de produtos e categorias, arquivamento sem perda do histórico, baixa automática de estoque a cada venda e registro de cada movimentação.
- **Importação e exportação de produtos** em CSV, com validação linha a linha antes de importar.
- **Relatórios:** faturamento por período, ticket médio, vendas por forma de pagamento, ranking de produtos e quantidade vendida por hora, com gráficos.
- **Backup e restauração** do banco de dados por arquivo.

## Integração com hardware

### Balança (Toledo Prix 3)

O serviço da balança (`src/main/services/scale.ts`) lê o peso pela porta serial no formato da Toledo, documentado em [`scale.md`](scale.md):

- interpreta os pacotes `[STX][peso][ETX]` enviados pela balança;
- só aceita o peso depois de receber leituras iguais em sequência, para não registrar o peso enquanto o produto ainda está balançando;
- detecta quando o cabo USB-serial é desconectado e reconecta sozinho quando ele volta.

### Impressora térmica (ESC/POS)

O serviço de impressão (`src/main/services/printer.ts`) monta o recibo em ESC/POS e envia por um de três adaptadores:

| Tipo | Uso |
| --- | --- |
| `usb` | Impressora ligada por USB, com `vid:pid` opcional |
| `network` | Impressora na rede, em `host:porta` |
| `file` | Grava o recibo em arquivo, para desenvolver sem impressora |

Os recibos gravados em arquivo podem ser conferidos com os scripts de [`scripts/`](scripts/README.md), que convertem o binário ESC/POS em texto ou HTML.

## Arquitetura

```
src/main/        processo principal: banco, regras de negócio, balança e impressora
preload/         ponte entre os processos (contextBridge)
src/renderer/    interface em React
src/shared/      tipos compartilhados, incluindo o contrato de IPC
```

- **A interface nunca acessa o banco.** Toda leitura e escrita passa por canais de IPC tratados no processo principal (`src/main/ipc.ts`).
- **O contrato de IPC é tipado de ponta a ponta:** cada canal existe em `src/shared/types.ts`, no preload e no processo principal.
- **Isolamento do renderer:** `contextIsolation` ligado e `nodeIntegration` desligado.
- **SQLite** com `better-sqlite3`, em modo WAL e com chaves estrangeiras. O arquivo fica na pasta de dados do usuário, fora do repositório.

## Stack

Electron 31 · React 18 · TypeScript · Vite · Tailwind CSS · Radix UI · SQLite (better-sqlite3) · serialport · escpos · Chart.js

## Como rodar

Requer Node.js 20 ou mais recente.

```bash
npm install          # também compila as dependências nativas (better-sqlite3, serialport)
cp .env.example .env # configure a impressora e o nome da loja
npm run dev          # sobe o Vite, o compilador do processo principal e o Electron
```

Configuração da impressora no `.env`:

```bash
MARKET_POS_PRINTER_TYPE=file          # usb | network | file
MARKET_POS_PRINTER_ADDRESS=./receipts # vid:pid, host:porta ou pasta
MARKET_POS_STORE_NAME=Mercado Familiar
```

Verificação:

```bash
npm run typecheck    # checa os dois alvos de compilação (renderer e processo principal)
npm run lint
```

## Build e distribuição

```bash
npm run build
```

O instalador para Windows é gerado pelo GitHub Actions (`.github/workflows/build-windows.yml`): ao publicar uma tag `v*`, o workflow compila o app, empacota com o electron-builder e anexa o instalador a uma release do GitHub.

## Atalhos de teclado

| Tecla | Ação |
| --- | --- |
| F1 | Nova venda |
| F2 | Buscar produto |
| F3 | Pagamento em dinheiro |
| F6 | Produtos |
| F7 | Relatórios |
| F8 | Novo produto (na tela de produtos) |
| Esc | Fecha a janela aberta ou cancela a venda |

## Próximos passos

- Pagamento por PIX e maquininha com a API do Mercado Pago (o serviço já existe em `src/main/services/payment.ts`, ainda sem implementação).
- Configurar um executor de testes. Os testes de impressão e de importação de produtos já estão escritos, mas ainda rodam de forma avulsa.
