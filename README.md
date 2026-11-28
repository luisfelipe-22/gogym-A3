# 🏋️ GoGYM | Training Club

> Treinos, hábitos e conquistas. No seu ritmo.

**[🔗 Abrir o protótipo do GoGYM no Figma](https://www.figma.com/proto/NtyWfGdl77u9Xar9efgkEO/Sem-t%C3%ADtulo?node-id=1-3&t=G2QAXHFryPPiBOuv-1)**

No arquivo, o protótipo está na camada "Primeiro projeto a3".

## 🎓 Informações acadêmicas
## 📋 Informações acadêmicas

| Item | Descrição |
|---|---|
| Projeto | GoGYM \| Training Club |
| Instituição | Universidade Potiguar (UnP) |
| Unidade | Salgado Filho |
| Curso | Ciência da Computação |
| Unidade curricular | Exploração Digital e Fundamentos Tecnológicos |
| Professor | Erivelton Lima |
| Período | 2º período |
| Semestre letivo | 2026.2 |
| Programa | UC NEST |
| Modalidade | Startup Nest |
| Atividade avaliativa | Projeto A3 |
| Versão | 1.0.0 MVP |
| Situação | Protótipo acadêmico desenvolvido no Figma |

## 📌 Sobre o projeto

O GoGYM é um protótipo acadêmico de aplicativo de academia para celular. Ele reúne treinos, hábitos e conquistas em um só lugar. No app, a pessoa acompanha o treino da semana, marca séries com cronômetro de descanso, registra água, hábitos e refeições e recebe o treino definido pelo seu personal. Foi pensado para quem treina em academia, para os personais que acompanham esses alunos e para a administração, que gerencia as contas e os vínculos entre alunos e personais.

## 🎯 Problema e proposta de solução

### O problema

Imagine uma pessoa que sai do trabalho e vai direto para a academia. Ao chegar, ela não lembra se hoje é dia de peito ou de perna. O personal passou a ficha de treino em papel, que ficou em casa. Durante o treino, ela conta as séries de cabeça, controla o descanso no cronômetro do celular e, no fim do dia, percebe que quase não bebeu água e não anotou nada do que comeu. Na semana seguinte, o personal não sabe se o aluno seguiu o plano.

A informação fica espalhada entre papel, memória e vários aplicativos. Isso dificulta manter a constância, principalmente para quem está começando.

### A proposta

O GoGYM organiza essa rotina em um único aplicativo:

- Treinos guiados: plano semanal com séries, repetições e cronômetro de descanso.
- Treino do seu personal: o personal atribui o treino pela ficha do aluno, e o aluno vê esse treino no próprio painel e recebe um aviso.
- Rotina saudável: hidratação com meta ajustável, checklist de hábitos, conquistas e diário alimentar.
- Avisos e lembretes: mensagens do sistema e lembretes automáticos, conforme as preferências do aluno.
- Gestão de acessos: a administração cadastra, altera e exclui contas e define quem é personal de quem.

## 👥 Público-alvo

| Público | Por que se beneficia |
| --- | --- |
| Pessoas que treinam em academia, especialmente iniciantes | Sabem o que treinar em cada dia, acompanham as séries e o descanso e criam constância com hábitos e conquistas. |
| Alunos acompanhados por personal | Recebem o treino e a orientação do personal direto no aplicativo, sem depender de ficha em papel. |
| Personal trainers | Veem apenas os alunos vinculados à sua conta e atribuem treinos pela ficha de cada um. |
| Administração da academia | Gerencia contas, perfis de acesso e vínculos entre alunos e personais, sem acesso a dados de saúde. |

## 🧩 Estrutura e funcionalidades do protótipo

### Perfis de acesso

O GoGYM tem três perfis com permissões diferentes. O perfil salvo na conta define qual área abre no login.

| Perfil | O que pode fazer | O que não pode acessar |
| --- | --- | --- |
| Aluno (Praticante) | Acompanhar treinos, séries e descanso; registrar água, hábitos e refeições; editar os próprios dados; ver o treino atribuído pelo personal | Dados de outros alunos e gestão de contas |
| Personal | Ver a lista Meus alunos, abrir a ficha de alunos vinculados e atribuir treinos | Fichas de alunos não vinculados, diário alimentar e dados corporais |
| Administrador | Cadastrar, alterar e excluir contas; definir o perfil de acesso e o personal responsável | Diários alimentares, hidratação e dados corporais |

### Acesso e conta

| Tela ou recurso | O que a pessoa pode fazer | Finalidade |
| --- | --- | --- |
| Entre na sua conta | Informar e-mail e senha, usar Mostrar para ver a senha e tocar em Entrar | Identificar a pessoa e abrir a área do seu perfil |
| Conheça o GoGYM | Ver os recursos, os três perfis, o passo a passo e a privacidade; seguir para Criar conta ou Entrar | Apresentar o aplicativo antes do cadastro |
| Criar conta | Preencher nome completo, e-mail, senha e confirmação | Criar uma conta de aluno (Praticante) |
| Esqueci minha senha | Informar o e-mail → Enviar instruções → Definir nova senha → Salvar nova senha | Representar o fluxo de recuperação e redefinição de senha |
| Questionário | Responder as etapas sobre idade, altura, peso, objetivo, frequência, experiência, alimentação e água | Personalizar o perfil no primeiro acesso |
| Seu espaço está pronto! | Tocar em Começar minha jornada | Concluir o primeiro acesso |

### Área do aluno

| Tela ou recurso | O que a pessoa pode fazer | Finalidade |
| --- | --- | --- |
| Início | Ver o progresso do dia, a hidratação, o Treino do seu personal, o Treino de hoje e o Acesso rápido | Reunir a rotina do dia em uma tela |
| Treinos (Meus treinos) | Escolher o dia da semana (Push, Pull, Legs, Upper, Lower e Descanso) e abrir cada exercício | Organizar o plano semanal |
| Detalhe do exercício | Ver a imagem, marcar séries, usar Concluir próxima série e descansar e escolher o tempo de descanso | Acompanhar o treino em tempo real |
| Hora do descanso | Pausar, reiniciar, escolher 30s, 60s, 90s ou 120s, Encerrar descanso ou Minimizar | Controlar o intervalo entre séries |
| Hidratação | + Adicionar 250 ml, + 150 ml, − 250 ml, ajustar a meta e ligar o lembrete | Acompanhar o consumo de água |
| Hábitos | Marcar o Meu checklist de hoje e ver Minha semana e as Conquistas | Incentivar a constância |
| Alimentação | + Registrar alimento, ver os registros, Mostrar histórico completo e excluir registros | Manter um diário alimentar |
| Academias Próximas | Ver o mapa ilustrativo, Informações, Ver rota e Favoritar | Representar a busca por locais para treinar |
| Perfil | Editar meus dados, Notificações e privacidade, Refazer questionário e Sair | Gerenciar a conta e as preferências |
| Avisos (sino) | Ver as Mensagens do sistema e os Lembretes automáticos | Informar novidades, como um treino atribuído |

### Área do personal

| Tela ou recurso | O que a pessoa pode fazer | Finalidade |
| --- | --- | --- |
| Painel do personal | Ver Meus alunos e tocar em Abrir ficha | Acompanhar os alunos vinculados |
| Ficha do aluno | Ver o Treino atual e os exercícios do plano; tocar em Atribuir treino ou Editar treino | Consultar o plano de cada aluno |
| Atribuir treino | Escolher a divisão de treino, escrever a orientação e tocar em Salvar e enviar ao aluno | Enviar o treino para o painel do aluno |

### Área do administrador

| Tela ou recurso | O que a pessoa pode fazer | Finalidade |
| --- | --- | --- |
| Gestão de acessos | Ver os totais de contas, personais e vínculos ativos e a lista Contas e permissões | Ter uma visão geral das contas |
| Cadastrar usuário | Informar nome, e-mail, senha inicial, perfil de acesso e personal responsável | Criar novas contas |
| Alterar acesso | Mudar o perfil da conta e o personal responsável | Gerenciar permissões e vínculos |
| Excluir | Confirmar ou cancelar a exclusão da conta | Remover o acesso de uma conta |

### Recurso de apoio à apresentação

| Recurso | O que faz |
| --- | --- |
| Ver todas as telas | Mostra todas as telas lado a lado, com filtros por Autenticação, Questionário, Aplicativo, Personal e Administrador. O botão Voltar ao app retorna ao uso normal. |

## 🧭 Jornada do usuário

O percurso abaixo pode ser reproduzido pela banca. A coluna Situação indica:

- ✅ Interação testada: a ação foi executada no navegador durante o desenvolvimento e mostrou o resultado esperado.
- 👁️ Botão visível (simulado): o botão existe e responde, mas representa uma função que não acontece de verdade no protótipo.

| Passo | O que fazer | Resultado esperado | Situação |
| --- | --- | --- | --- |
| 1 | Na tela inicial, tocar em Conheça o GoGYM | Abre a apresentação do aplicativo | ✅ |
| 2 | Tocar em Criar conta e preencher os campos | Aparece Conta criada com o botão Ir para o login | ✅ |
| 3 | Entrar com a conta nova | Abre o questionário, a tela Seu espaço está pronto! e depois o Início | ✅ |
| 4 | Sair e entrar com a conta do personal | Abre o painel do personal com Meus alunos | ✅ |
| 5 | Abrir ficha de um aluno → Editar treino → Salvar e enviar ao aluno | Aparece Treino atribuído | ✅ |
| 6 | Sair e entrar com a conta do aluno vinculado | O sino mostra um aviso novo e o Início exibe o Treino do seu personal | ✅ |
| 7 | Tocar em Ver treino atribuído → abrir um exercício → Concluir próxima série e descansar | Abre a tela Hora do descanso com o cronômetro | ✅ |
| 8 | Em Alimentação, usar + Registrar alimento e salvar | Aparece Alimento registrado e o item entra no diário | ✅ |
| 9 | Em Perfil, tocar em Sair | Volta para Entre na sua conta | ✅ |
| 10 | Entrar com a conta do administrador → Cadastrar usuário → Alterar acesso → Excluir | As mudanças aparecem na lista Contas e permissões | ✅ |
| 11 | Em Esqueci minha senha, tocar em Enviar instruções | Aparece Envio confirmado, mas nenhum e-mail real é enviado | 👁️ |
| 12 | Em Academias Próximas, tocar em Permitir localização (demo) e Ver rota | Aparece uma mensagem simulada; não há localização nem rota reais | 👁️ |

## ▶️ Como acessar e demonstrar

1. Abra o link do projeto no Figma: [GoGYM no Figma](https://www.figma.com/proto/NtyWfGdl77u9Xar9efgkEO/Sem-t%C3%ADtulo?node-id=1-3&t=G2QAXHFryPPiBOuv-1).
2. No canvas, localize a camada "Primeiro projeto a3".
3. Interaja com o protótipo como em um aplicativo de celular, começando pela tela Entre na sua conta.
4. Para ver tudo de uma vez, use Ver todas as telas e depois Voltar ao app.
5. Para demonstrar cada perfil, use as contas de demonstração abaixo. A senha é informada pela equipe durante a apresentação.

| Perfil | Conta de demonstração |
| --- | --- |
| Aluno | Alex Silva |
| Personal | Bruno Martins |
| Administrador | Camila Rocha |

💡 Também é possível criar uma conta nova pela opção Criar conta.

## 🛠️ Tecnologias e ferramentas

| Tecnologia ou ferramenta | Função no projeto |
| --- | --- |
| Figma | Ambiente onde o protótipo foi criado e é apresentado. O protótipo navegável foi feito no Figma Make e fica dentro do arquivo do Figma. |
| HTML, CSS e JavaScript | Base do protótipo gerado no Figma Make: estrutura das telas, visual e interações. |
| Vite | Ferramenta usada pelo Figma Make para executar e visualizar o protótipo. |
| Armazenamento local do navegador (localStorage) | Guarda os dados da demonstração, como contas, treinos, registros e preferências, no próprio navegador. |
| Google Fonts | Fontes Inter e Space Grotesk usadas na interface. |
| Geração de imagens por IA | Criação das imagens ilustrativas dos exercícios e das telas de apresentação, como apoio à prototipação. |
| GitHub | Repositório público para divulgar e documentar o projeto. |
| Markdown | Estruturação do README |
| Claude Opus 5.5 | Assistente de IA usado pela equipe no projeto. |
| ChatGPT Astra 6.2 | Assistente de IA usado pela equipe no projeto. |

## 🔒 Privacidade e limitações do MVP

### Dados fictícios e armazenamento

Dados fictícios: todas as contas, nomes, e-mails e academias são inventados. A própria interface avisa: "Este login usa somente dados fictícios."

Armazenamento no navegador: os dados ficam salvos apenas no navegador usado, como indica a mensagem "Dados salvos apenas neste navegador." Não há servidor nem banco de dados.

Separação por perfil:

cada aluno vê apenas os próprios registros;

o personal só abre fichas de alunos vinculados à sua conta;

a administração não vê diários alimentares, hidratação nem dados corporais.

### Limitações para quem vai avaliar

| Limitação | O que significa na demonstração |
| --- | --- |
| Sem servidor | Os dados não são compartilhados entre computadores ou navegadores diferentes. Limpar os dados do navegador apaga as informações. |
| Recuperação de senha simulada | O envio de e-mail é apenas representado, e a redefinição não altera a senha real da conta. |
| Senhas de demonstração | As senhas são fictícias e ficam salvas no navegador, sem a proteção que um sistema real exigiria. |
| Localização e mapa | O mapa de Academias Próximas é ilustrativo, sem localização real. Ver rota não abre rotas. |
| Notificações | Os avisos e lembretes aparecem só dentro do aplicativo. Nenhuma notificação é enviada para o celular. |
| Treinos de exemplo | Exercícios, séries e repetições são exemplos do protótipo e não substituem a orientação de um profissional. |
| Imagens ilustrativas | As imagens dos exercícios foram geradas por IA e servem para identificar o movimento. |

## ✅ Validação e trabalhos futuros

### Critérios para avaliar o protótipo

- Navegação completa: cada botão importante leva a uma tela correspondente, sem caminhos sem saída.
- Perfis distintos: aluno, personal e administrador veem áreas e permissões diferentes.
- Resultado visível: cadastrar, editar, registrar, atribuir e excluir mostram uma confirmação.
- Jornada entre perfis: o treino atribuído pelo personal aparece para o aluno.
- Clareza visual: textos legíveis, botões identificáveis e padrão visual igual entre as telas.
- Facilidade de uso: as principais funções são encontradas pelo menu inferior e pelo Acesso rápido.

### Testes realizados

Durante o desenvolvimento, os fluxos foram testados em um navegador (Chromium), com um roteiro automatizado que clica nos botões e preenche os campos como um usuário. A bateria cobriu:

- Acesso: login, cadastro com validações, recuperação de senha e questionário.
- Área do aluno: início, treinos, séries e descanso, hidratação, hábitos, alimentação, academias, perfil, avisos e saída.
- Área do administrador: cadastro, alteração de acesso, vínculo com personal, exclusão e proteção da própria conta.
- Persistência e privacidade: dados mantidos após recarregar a página e separação entre alunos.

Na última execução registrada, as 171 verificações foram aprovadas, sem erros.

Ainda não foram feitos testes com usuários reais.

### Sugestões de melhorias futuras

- Autenticação real, com senhas protegidas e banco de dados em servidor.
- Envio real de e-mail na recuperação de senha.
- Notificações no celular para lembretes de treino e hidratação.
- Mapa com localização real, mediante permissão do usuário.
- Vídeos de execução dos exercícios.
- Relatórios de evolução para aluno e personal.
- Recomendações de treino com apoio de IA, sempre revisadas pelo personal.
- Testes de usabilidade com alunos e personais.

## 👨‍💻 Equipe e finalidade acadêmica

| Integrante |
| --- |
| Luis Felipe Pinheiro e Silva |
| Lara Torres Baracho |
| Pedro Henrique Bonifácio Pinheiro |
| Arthur Henrique Nascimento |
| Vítor Pereira Cirilo |

O GoGYM | Training Club foi desenvolvido para a avaliação A3 do curso de Ciência da Computação da Universidade Potiguar (UnP), unidade Salgado Filho. O objetivo da entrega é transformar uma ideia em um MVP navegável e mostrar como uma solução digital pode ser planejada a partir de um problema real. O protótipo considera os usuários, os perfis de acesso e suas permissões, as funcionalidades, a experiência de uso, a privacidade e o uso responsável da tecnologia.
