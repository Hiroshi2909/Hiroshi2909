<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./banner-light.svg">
  <img src="./banner-dark.svg" alt="Hiroshi Sumihara, desenvolvedor Python em Goiânia" width="100%">
</picture>

<sub>[English version](./README.en.md)</sub>

Sou desenvolvedor Python. Crio e mantenho os sistemas internos do 3º Registro de Imóveis de Goiânia (intranet, help desk e site institucional), do banco de dados à tela e do servidor à publicação automática.

O código do trabalho pertence ao cartório e fica em repositórios privados. Abaixo descrevo cada sistema e o que fiz nele. O TrophyPop é pessoal e público.

## Projetos

- **Portal do colaborador**: intranet do cartório, usada todo dia por cerca de 40 colaboradores, com feed, chat em tempo real, notificações, acervo de documentos e ponto digital integrado à API do sistema de ponto eletrônico.<br>
  Sou o autor principal. Criei a base, o chat, o feed, o ponto digital e a operação, em Python, Flask e PostgreSQL. A suíte tem mais de 1.700 testes automatizados. O atualizador testa cada versão contra uma cópia do banco antes de trocar e volta à anterior se a nova falhar.

- **Help desk**: chamados de TI do cartório, com chat em cada chamado, status automáticos que indicam de quem é a vez de agir, relatórios de tempo de primeira resposta e de resolução, e um módulo de demandas internas.<br>
  Criei o projeto e a base, em Flask e PostgreSQL. Também escrevi o editor de texto rico, sem biblioteca, e a publicação automática, que volta ao commit anterior se o serviço falhar na checagem de saúde. Hoje o sistema evolui com outro colega do time.

- **Site institucional**: site público do cartório, com catálogo de serviços, documentos necessários, modelos de requerimento, emolumentos e FAQ.<br>
  Sou o autor principal, do back-end em Flask aos testes e à publicação automática. O conteúdo é versionado em código, sem banco de dados, e a busca em português é própria, tolerante a acento e plural.

- **[TrophyPop](https://github.com/Hiroshi2909/TrophyPop)**: projeto pessoal, um aplicativo de bandeja para Windows que mostra pop-ups de troféu inspirados nos consoles quando o jogador desbloqueia conquistas na Steam.<br>
  Escrevi em C# e WPF (.NET 10), sem dependência de terceiros. Sem jogo aberto, o app fica parado até o Windows avisar de uma mudança, sem polling. Os clipes são gravados em H.264 pela Media Foundation, com interop COM escrito à mão, sem ffmpeg.

## Detalhes técnicos

<details>
<summary>Portal do colaborador</summary>

Feito em Python 3.12, Flask, SQLAlchemy 2 e PostgreSQL (SQLite em desenvolvimento). As telas usam Jinja2, com JavaScript e CSS próprios, sem framework nem etapa de build. No servidor, nginx e systemd.

- Substituiu uma intranet de terceiros. O histórico de chat dela foi importado inteiro, lido em fluxo, com modo de ensaio.
- O tempo real usa long polling, sem WebSocket, e as consultas esperam sem segurar conexão do banco.
- O ponto digital tem cartão do mês, pedidos de ajuste e de ausência com decisão do RH, painel ao vivo, férias e folgas. A API do sistema de ponto tem uma cota horária apertada de consultas, então a contagem é persistida, há caches e leitura noturna, e escrevi um simulador de cota que roda sem rede.
- A hora oficial vem por NTP, em vez do relógio da máquina de cada pessoa.
- Na publicação, o atualizador monta a versão nova numa pasta separada, testa contra uma cópia do banco e só então troca. Se a versão nova falhar, volta sozinho para a anterior.
- Os testes usam pytest e rodam no GitHub Actions a cada push e pull request.
- Em segurança e LGPD, o portal tem senhas com scrypt, proteção contra CSRF, CSP sem script inline, validação de uploads, notas sensíveis cifradas com AES-256-GCM, auditoria de ações e dados pessoais fora dos logs.
- O backup é diário, com cópia fora do servidor. A migração de SQLite para PostgreSQL foi feita com ensaio e caminho de volta.
- O feed tem publicações, eventos, enquetes, comentários e reações. O chat tem conversas diretas e em grupo, anexos, reações e presença.
- O portal também tem notificações no sino e por push do navegador com o portal fechado, acervo com confirmação de leitura e busca, calendário, treinamentos com quiz, notas pessoais, controle de obrigações com vencimento por dia útil e permissões por grupo.

</details>

<details>
<summary>Help desk</summary>

Feito em Python, Flask, SQLAlchemy 2 e PostgreSQL (SQLite em desenvolvimento), com Jinja2 e JavaScript puro.

- O status de cada chamado é derivado de quem escreveu por último e de haver técnico atribuído, e assim indica de quem é a vez de agir. Chamados parados fecham por inatividade.
- O chat se atualiza por polling incremental com cursores. As notificações saem no sistema, no navegador e por e-mail.
- O editor de texto rico é próprio, sem biblioteca, com sanitização de HTML por lista branca no servidor, ao gravar e ao exibir.
- Os relatórios trazem tempo de primeira resposta e de resolução (média e mediana) e exportam em CSV.
- O módulo de demandas internas do setor tem prazo, checklist e conferência em até 3 etapas. Há também um mapa das estações de trabalho em 2D.
- Papéis e permissões (RBAC) e auditoria fazem parte da base.
- A publicação é automática: o script valida o commit, confere a saúde do serviço e volta ao commit anterior se falhar.

</details>

<details>
<summary>Site institucional</summary>

Feito em Python, Flask e Jinja2, com JavaScript e CSS próprios. No servidor, nginx e systemd. O site é público e o código é privado.

- O conteúdo é versionado em código, sem banco de dados: alterar o site é fazer um commit, e a publicação é automática.
- A busca é própria, em português e sem biblioteca, tolerante a acento e plural, com ranking por peso de campo e autocomplete.
- A calculadora de emolumentos e as avaliações do Google são consumidas por rotas do servidor, de modo que as chaves nunca chegam ao navegador.
- O formulário de contato tem anti-spam invisível em camadas, sem CAPTCHA nem serviço externo.
- CSP com nonce por requisição, proteção contra CSRF e limite de requisições. Fontes e ícones são auto-hospedados.
- Acessibilidade com VLibras, contraste, tamanho de fonte e navegação por teclado. SEO técnico com sitemap e JSON-LD.
- Cerca de 90 testes com pytest, inclusive de propriedades de segurança e privacidade.

</details>

Contato: [LinkedIn](https://www.linkedin.com/in/hiroshi-sumihara)
