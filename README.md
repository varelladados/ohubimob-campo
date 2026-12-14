# OHubImob Campo

App de campo do corretor de imóveis — leads, agenda, portfólio, arquivos e WhatsApp, funcionando **offline**, num arquivo só.

👉 **[Abrir o app](https://varelladados.github.io/ohubimob-campo/)**

## O que é

Uma PWA instalável: abre no navegador do celular e pode ser adicionada à tela inicial, virando um app com ícone próprio, tela cheia e funcionamento offline. Não precisa de servidor, conta ou instalação de loja — o banco de dados (SQLite via sql.js) roda inteiro dentro do navegador, no próprio aparelho.

## Instalar no celular

- **Android (Chrome):** abra o link, vá em **Mais** e toque em "Adicionar à tela inicial"
- **iPhone (Safari):** abra o link, toque em **Compartilhar** e depois em **Adicionar à Tela de Início**

Depois de instalado, funciona sem internet.

## O que funciona de verdade

- Cadastro de leads (venda e captação), imóveis, clientes e visitas — tudo persistido localmente
- Central "Hoje" e Agenda calculadas ao vivo sobre o banco
- Ligar e abrir WhatsApp direto de qualquer contato
- Notas por **voz** (transcrição real), texto ou **câmera**
- Arquivos: fotografa documentos, vincula a cliente/imóvel/lead e compartilha
- Calculadoras: financiamento, comissão e CMA (comparando com o próprio portfólio)
- Exportar/importar o banco (`.sqlite`) pra levar os dados de um aparelho a outro
- Backup automático numa pasta do aparelho (no Chrome) e **cópia na nuvem** opcional, cifrada no próprio aparelho
- **Apagar de vez os dados de uma pessoa** (no fim da ficha): sai do aparelho, da lixeira e das cópias que o próprio app fez; arquivo exportado à mão fica por sua conta

## O que é inventado e o que é real

- **Inventados:** o portfólio próprio (os imóveis com código curto, como `V1` e `R2`), os clientes, os leads e os telefones. Existem só pra dar o que ver na primeira abertura.
- **Reais:** os imóveis com código **`MK-`** são uma **amostra de mercado** — 59 anúncios públicos de imóveis à venda no DF, de uma rede de imobiliárias, recebidos em 14/09/2026. Estão aqui para testar a ferramenta com volume e com preço de verdade. **Não são captação nossa**, e cada um diz isso na própria ficha. Nenhum nome ou telefone de corretor foi transcrito.

Use **Mais › Recomeçar do zero** pra limpar tudo e cadastrar os seus.

## Limitações desta versão

- Os dados ficam **só neste aparelho**, a não ser que você ligue a **cópia na nuvem** (Mais › Dados locais). Ligada, uma cópia do banco sai do aparelho **já cifrada**, com uma chave que só você guarda: o serviço guarda um texto que não consegue ler. Fotos, áudios e arquivos não vão. Chave perdida é cópia perdida
- Ligado o **aviso com o app fechado** (Mais › Agenda e avisos), saem do aparelho só os *horários* dos avisos e o endereço de notificação do navegador: nenhum nome, título, telefone ou local
- Não há conta, login nem sincronização entre celulares (pra mover, use exportar/importar)
- O texto extraído por OCR das fotos é **simulado** — a foto é real, a leitura automática ainda não
- Geração de conteúdo por IA não está incluída
- A transcrição por voz depende do navegador (funciona no Chrome; exige HTTPS e permissão de microfone)
