# Política de Privacidade do VisorOS

Última atualização: 12 de dezembro de 2026

O VisorOS ("o app") é um app Android que conecta o seu celular aos óculos inteligentes Even Realities G2 e mostra neles informações do celular. Ele é desenvolvido por **André Badini** ("nós") e **não é um produto oficial da Even Realities**.

Contato sobre privacidade: **andrebadini@gmail.com**

## 1. Resumo

- **O VisorOS não tem servidor próprio, conta de usuário, anúncios nem análise de uso própria.** Não vendemos nem recebemos os seus dados.
- A maior parte do trabalho é feita **no próprio celular**: reconhecimento de voz, leitura das notificações, agenda, contatos, documentos, tradução no aparelho, IA no aparelho (Gemma e Gemini Nano) e a "Tela do celular".
- Alguns recursos só funcionam falando com **serviços de terceiros pela internet** (clima, mapas, busca, IA em nuvem, notícias e outros). Quando você usa esses recursos, o app envia a esses serviços apenas o necessário, como descrito na seção 4.
- Senhas, tokens e chaves que você cadastra ficam no armazenamento seguro do Android (Keystore) e só são enviados ao serviço a que pertencem.

## 2. Dados acessados no celular e para quê

O app só acessa o que você autorizar. Cada permissão pode ser negada ou revogada nos Ajustes do Android; os recursos que dependem dela deixam de funcionar.

| Dado / permissão | Para que é usado | Sai do celular? |
|---|---|---|
| **Notificações** (acesso às notificações) | Mostrar mensagens, chamadas e avisos nos óculos; responder, dispensar e controlar mídia | Não, exceto se você ligar o contexto de notificações para uma IA em nuvem (seção 4.3) |
| **Agenda** | Mostrar e criar compromissos | Só no contexto de IA em nuvem, se ligado |
| **Contatos** | Achar pessoas pelo nome para ligar ou mandar mensagem | Não |
| **Telefone** (estado, atender, ligar) | Mostrar quem liga, atender, recusar e ligar pelos óculos | Não |
| **SMS** (enviar) | Enviar a mensagem de texto que você ditou | Vai pela operadora ao destinatário que você escolheu |
| **Localização** | Clima local, navegação passo a passo, contexto de IA (desligado por padrão) e plugins que você instalar | Sim, aos serviços da seção 4.1 e 4.2 |
| **Microfone** (dos óculos e do celular) | Comandos de voz, ditado, legendas e teleprompter; a frase de ativação opcional ("Olá Jarvis"), ouvida pelo microfone do celular só com a opção ligada e os óculos conectados | **Não.** O reconhecimento roda no celular (Whisper/sherpa-onnx), assim como o detector da frase de ativação. O áudio não é gravado em log nem enviado, exceto ao plugin que você instalar e que peça microfone (seção 4.6) |
| **Câmera** (do celular) | App Câmera: o celular tira a foto e os óculos servem de visor e disparador | **Não.** A prévia (uma imagem pequena, em tons de cinza) vai só aos óculos, por Bluetooth. As fotos ficam na galeria do celular, em Imagens › VisorOS. Nada é enviado pela internet nem a uma IA. O local só é gravado na foto se você ligar essa opção |
| **Bluetooth / dispositivos próximos** | Conectar aos óculos e ao anel e ler a bateria de acessórios que o Android informa (ou, se você ligar a leitura direta, perguntando aos próprios óculos e ao anel) | Não (só entre celular e óculos) |
| **Tela do celular** (serviço de acessibilidade) | Mostrar nos óculos os textos e botões do app aberto e tocar, rolar e digitar **apenas quando você manda** | **Não.** Nada do que é lido é gravado, enviado pela internet ou a qualquer IA. Campos de senha, tela de bloqueio, cortina de notificações, telas de permissão e apps bloqueados (bancos, pagamentos, autenticadores, gerenciadores de senha) não são lidos |
| **Alarmes exatos, Não perturbe, sobreposição, ignorar otimização de bateria, iniciar com o sistema** | Lembretes no horário, controle do Não perturbe, abrir apps pelos óculos e manter a conexão com os óculos | Não |
| **Arquivos que você abre ou compartilha com o app** | Leitura de documentos nos óculos | Só se você pedir um resumo ou tradução a uma IA em nuvem |

## 3. Dados guardados no celular

Preferências, notas, tarefas, transcrições, histórico de conversas com o assistente, cache de e-mail, rotas recentes e favoritos ficam na área privada do app no celular.

- **Exclusão:** você apaga itens dentro de cada app (por exemplo, apagar transcrições ou conversas), ou tudo de uma vez em Ajustes do Android → Apps → VisorOS → Armazenamento → Limpar dados. Desinstalar o app também apaga tudo.
- **Modelos baixados** (voz, Gemma, tradução): ficam no celular e podem ser apagados nas telas de cada recurso.

## 4. Serviços de terceiros e o que recebem

Usar um destes serviços é opcional e acontece só quando você usa o recurso correspondente. Cada serviço tem a sua própria política de privacidade e recebe também, como em qualquer conexão de internet, o seu endereço IP e informações técnicas da conexão.

### 4.1 Clima, mapas e navegação

| Serviço | Quando | O que é enviado |
|---|---|---|
| **Open-Meteo** (api.open-meteo.com, geocoding-api.open-meteo.com) | Clima no painel e no app Clima | Coordenadas **arredondadas a 2 casas (~1 km)** ou o nome da cidade buscada |
| **OpenStreetMap**: tile.openstreetmap.org (mapa), Photon/komoot (busca), Valhalla (valhalla1.openstreetmap.de) e OSRM (router.project-osrm.org) (rotas), Overpass (overpass-api.de, overpass.kumi.systems, overpass.private.coffee) (ruas e limites de velocidade) | Navegação própria | O texto buscado, os pontos de partida e chegada, a sua posição durante a rota e a área do mapa exibida |
| **Google Maps Platform** (Routes e Places) | Somente se você cadastrar a **sua** chave do Google | O mesmo que acima, enviado ao Google com a sua chave |

### 4.2 Busca, leitura, notícias e cotações

| Serviço | Quando | O que é enviado |
|---|---|---|
| **DuckDuckGo**, com **Bing** de reserva | Busca na web | O texto buscado |
| **Wikipédia** (pt.wikipedia.org) | Busca e leitura na Wikipédia | O termo buscado |
| **Sites que você abre** no navegador do app | Quando você abre o endereço | O pedido normal de uma página web |
| **Feeds de notícias (RSS)**: Google Notícias, g1, BBC News Brasil, The Verge e os que você adicionar | Widget de notícias, se ligado | Apenas o pedido do feed |
| **Cotações**: AwesomeAPI (economia.awesomeapi.com.br), Yahoo Finance | Widget de cotações, se ligado | Os códigos das moedas ou ativos escolhidos |

### 4.3 Inteligência artificial

- **No aparelho (nada sai do celular):** Gemma (Google AI Edge LiteRT-LM) e Gemini Nano (AICore do Android, quando disponível). O Gemini Nano é fornecido pelo Android e está sujeito aos termos do Google para o AICore.
- **Em nuvem, só se você cadastrar a sua chave:** DeepSeek, Anthropic (Claude), Google (Gemini API), OpenAI, OpenRouter, Groq ou qualquer servidor compatível com OpenAI que você informar.
  - **O que é enviado:** a sua pergunta ou o conteúdo sobre o qual você pediu ajuda (mensagem a responder, e-mail, documento, página, transcrição ou texto a traduzir). Também vai o **contexto do celular que estiver ligado** em Assistente → Dados: data e hora, bateria e rede, compromissos de hoje e amanhã, até 10 notificações não lidas (app, título e primeira linha), tarefas, notas e localização aproximada (esta desligada por padrão). O interruptor **"Enviar contexto do celular a provedores na nuvem"**, no mesmo lugar, decide se agenda e notificações acompanham os pedidos feitos a um provedor de nuvem; desligado, elas só são usadas pelos modelos que rodam no aparelho. Quando você pede uma ação (por exemplo, "o que tenho na agenda?"), o resultado da ferramenta usada vai ao modelo que está respondendo.
  - **Quem recebe:** o envio vai direto do seu celular ao provedor, com a **sua** chave. Nós não recebemos nem guardamos esse conteúdo. Cada provedor trata os dados pela política dele.
- **"Apoio à conversa" das legendas:** só funciona depois do seu consentimento explícito no visor.
- **Denunciar resposta da IA:** a denúncia (motivo, provedor/modelo, data e o seu comentário) fica guardada no aparelho, em Assistente → Dados → Denúncias, onde você pode apagá-la ou exportá-la. Ela só chega a nós se você tocar em "Enviar ao desenvolvedor", que abre um e-mail já preenchido para você mesmo enviar; o texto da pergunta e da resposta só entra nesse e-mail se você marcar essa opção. Usamos isso apenas para melhorar o app.

### 4.4 Downloads de modelos

| Serviço | O que é baixado | O que é enviado |
|---|---|---|
| **GitHub** (github.com, releases do projeto sherpa-onnx) | Modelos de voz Whisper | Só o pedido de download |
| **Hugging Face** (huggingface.co) | Modelo Gemma | Só o pedido de download |
| **Google** (ML Kit) | Modelos de tradução | Só o pedido de download |

### 4.5 Bibliotecas do Google (ML Kit)

As funções de tradução no aparelho, identificação de idioma e Gemini Nano usam o Google ML Kit. Segundo o Google, o ML Kit envia ao Google, por HTTPS, informações do aparelho (fabricante, modelo, versão do Android), do app (nome do pacote e versão), métricas de desempenho, configuração da função (por exemplo, os idiomas escolhidos) e, no caso do GenAI, identificadores, **para diagnóstico e análise de uso do próprio ML Kit**. O Google afirma que não transfere esses dados a terceiros. Detalhes: https://developers.google.com/ml-kit/android-data-disclosure. O texto que você traduz é processado no aparelho.

### 4.6 Serviços e códigos que você mesmo configura

- **E-mail:** o app conecta ao servidor IMAP/SMTP da sua conta (Gmail, iCloud, Outlook, Yahoo ou outro) com a senha de app que você informar.
- **Terminal, Claude Code e OpenClaw:** o app conecta aos servidores SSH ou ao gateway que você cadastrar. Os comandos e textos que você enviar vão a esses servidores. Um gateway cadastrado com `http://` recebe os dados **sem criptografia**, a menos que a rede (por exemplo Tailscale) já a ofereça.
- **Atalhos:** um atalho do tipo webhook envia ao endereço que você definiu o conteúdo que você configurou.
- **Plugins (.ehpk):** plugins são **código de terceiros** que você instala. Conforme o que o plugin declarar e você permitir, ele pode receber a sua localização, o áudio do microfone dos óculos, imagens que você escolher na galeria e o número de série dos óculos, e pode se comunicar com a internet. O tratamento desses dados é de responsabilidade do autor do plugin. Só instale plugins de quem você confia.
- **Leitura em voz:** usa o motor de voz instalado no Android (Samsung, Google ou outro), escolhido por você nos ajustes do Android, sujeito à política desse fornecedor.

### 4.7 Óculos e anel

A comunicação com os óculos G2 e o anel R1 é feita por Bluetooth, diretamente entre o celular e os dispositivos, pela biblioteca Even Enterprise SDK. A licença Enterprise que você importa fica no celular e não é registrada em log.

## 5. Compartilhamento

Não vendemos dados. Não compartilhamos dados com anunciantes ou corretores de dados. Os únicos envios a terceiros são os descritos na seção 4, feitos diretamente do seu celular quando você usa o recurso correspondente.

## 6. Segurança

- Credenciais ficam no Android Keystore.
- Conteúdo de notificações, mensagens, e-mails, áudio do microfone e a licença dos óculos não são registrados em log.
- As conexões aos serviços da seção 4 usam HTTPS, exceto endereços `http://` que você mesmo cadastrar (seção 4.6) e o servidor interno dos plugins, que roda dentro do próprio celular (127.0.0.1).

## 7. Crianças

O VisorOS não é destinado a menores de 18 anos e não coleta intencionalmente dados de crianças.

## 8. Seus direitos (LGPD)

Como não mantemos servidores nem contas, os dados do app ficam sob o seu controle no celular (seção 3). Para dados enviados a terceiros (seção 4), exerça os seus direitos diretamente com cada serviço. Para dúvidas, para pedir a exclusão de uma denúncia de IA enviada (seção 4.3) ou para qualquer outro pedido, escreva para **andrebadini@gmail.com**.

## 9. Mudanças

Se esta política mudar, a nova versão será publicada neste endereço com a data atualizada. Mudanças relevantes serão avisadas no app.

---

[English version](privacy-policy.en.md)
