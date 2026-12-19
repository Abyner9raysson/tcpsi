# Melhorias · Thayse Cavalcante — Psicologia online e agendamento

Registro das melhorias do protótipo: o que foi pedido, como foi resolvido e o que ainda está pendente.

| | |
|---|---|
| **Site (demonstração)** | https://abyner9raysson.github.io/tcpsi/ |
| **Repositório** | https://github.com/Abyner9raysson/tcpsi |
| **Arquivo do protótipo** | `index.html` (versão oficial e mais recente) |
| **Última atualização** | 19/12/2026 |

**Legenda:** `[x]` concluído e funcional · `[ ]` pendente · ⬜ a fazer · 🟡 em definição · 🔵 planejado para versão futura

---

## Resumo

| Status | Quantidade |
|---|---|
| ✅ Concluídas | 22 |
| ⬜ A fazer | 2 |
| 🟡 Em definição | 1 |
| 🔵 Versão 2.0 | 1 |

---

## 🟡 Pendentes

### Ficha do agendamento

- [ ] **Remover a opção "Ligar" da ficha** 🟡 *a definir*
  - **Pedido:** avaliar a remoção do botão "Ligar" na ficha do agendamento.
  - **Status:** aguardando decisão antes de implementar.

### Área da equipe no celular

- [ ] **Interruptores liga/desliga: confirmar a área de toque**
  - **Situação:** nas telas Equipe e Usuários, o interruptor é desenhado com 46×28 px, abaixo dos 44 px recomendados para o dedo. Em telas de toque, a área que aceita o toque foi ampliada para 50×44 px, sem mudar o desenho.
  - **A fazer:** testar se a área ampliada responde ao toque em todo o espaço, no celular e no tablet.

- [ ] **Textos terminando em "…" nas listas em telas de 320 px**
  - **Situação:** em celulares estreitos (320 px), a linha secundária das listas da Agenda e de Agendamentos (ex.: "Thayse Cavalcante · Psicoterapia…") e o e-mail na tela Usuários são cortados com "…". O texto completo aparece ao abrir o item.
  - **A fazer:** decidir se essas linhas devem quebrar em duas em vez de cortar, e aplicar.

---

## ✅ Concluídas

### 1. Agenda

- [x] **Horários livres por profissional na visão de calendário**
  - **Pedido:** ao selecionar um profissional na Agenda, ver os atendimentos dele de forma individual e também os horários disponíveis de cada dia, dentro da janela de atendimento dele.
  - **Solução:**
    - Os horários livres aparecem tracejados nas visões Dia e Semana.
    - Contagem de horários livres por dia nas visões Semana e Mês; no celular, aparecem em lista.
    - Clicar num horário livre abre o novo agendamento já preenchido (profissional, dia e hora).
    - Hoje eles são ligados e desligados pela aba "Horários disponíveis" (ver o item abaixo). Antes, só um botão que aparecia com um único profissional selecionado fazia isso.

- [x] **Aba "Horários disponíveis" na Agenda**
  - **Pedido:** no menu da Agenda, mais uma aba para ver os horários ainda disponíveis do dia, nas visões Dia e Semana.
  - **Solução:**
    - Nova aba **Horários disponíveis** ao lado de Dia, Semana e Mês, sempre visível, com o total de horários livres do período na tela (do dia, da semana ou do mês). No celular, na visão Semana, o número acompanha o dia selecionado na faixa, porque a lista embaixo é desse dia. Na visão Lembretes a aba não aparece.
    - Funciona com qualquer filtro, inclusive "Todos". Antes, os horários livres só apareciam com um único profissional selecionado, e o botão ficava escondido.
    - No dia de hoje, só entram os horários que ainda não passaram.
    - **Dia:** horários livres tracejados na coluna de cada profissional. **Semana:** tracejados na grade; com mais de um profissional, entram na coluna de cada dia, em ordem de hora e com a cor do profissional. **Mês:** contagem por dia. **Celular:** os horários livres do dia aparecem como botões acima da lista.
    - Clicar num horário livre abre o novo agendamento já preenchido com profissional, dia e hora.
    - A escolha (ligada ou desligada) fica guardada no aparelho. Começa desligada.
    - A regra 7 em Ajustes > Regras e premissas foi atualizada.
    - Conferido em 1440, 1024, 390 e 320 px: a contagem da aba bate com o que aparece na tela, nada passa da largura da tela e, no celular, a aba tem 44 px de altura.

- [x] **Disparo de lembretes de consultas confirmadas**
  - **Pedido:** uma visualização na Agenda para envio/disparo de lembretes das consultas já confirmadas.
  - **Solução:**
    - Nova aba **Lembretes** na Agenda, só com atendimentos **confirmados**.
    - Janela ajustável: 24 h, 48 h, 3 dias ou 7 dias.
    - Envio pelo WhatsApp com mensagem pronta, registro no histórico e opção "Reenviar".
    - Ações em lote: "Copiar mensagens" e "Marcar todos como enviados".
    - Remarcar um atendimento zera o lembrete, para o paciente receber o novo horário.

- [x] **Cartão "Confirmados na semana" mais claro**
  - **Pedido:** deixar o cartão mais intuitivo ou exibir outro dado mais útil.
  - **Solução:**
    - O cartão virou **Lembretes a enviar** (clicável, leva à aba Lembretes).
    - O cartão de ocupação passou a mostrar as horas: "Xh agendadas de Yh disponíveis".

- [x] **Aviso de atendimentos que já aconteceram e não foram fechados**
  - **Pedido:** avisar quando um atendimento já passou e não foi marcado como realizado, sem engessar o sistema, já que a duração é uma média e o atendimento pode terminar antes. Ao marcar como realizado antes do fim previsto, pedir um motivo.
  - **Solução:**
    - Aviso fixo na Agenda ("X atendimentos já aconteceram e ainda não foram fechados") com o botão "Revisar agora".
    - Filtro **A fechar** na lista de agendamentos e alerta na ficha do atendimento.
    - Dá para marcar **Realizado** assim que o atendimento começa.
    - Antes do fim previsto, o sistema exige escolher um **motivo** da lista (sem campo de detalhe), que vai para o histórico.

### 2. Equipe e regras de horário

- [x] **Horários conforme expediente e intervalo do profissional**
  - **Pedido:** oferecer os horários de acordo com o início e o fim do expediente de cada profissional e com o intervalo dele; a tarde começa 10 minutos depois do fim do intervalo (ex.: intervalo de 13:30 às 14:00 → tarde a partir de 14:10).
  - **Solução:** aplicado. A folga após o intervalo é configurável em Ajustes.

- [x] **Especialidade e tipos de atendimento**
  - **Pedido:** no cadastro de profissional, trocar "Atendimento" por "Especialidade" e adicionar os **tipos de atendimento** (tipos de consulta de cada profissional). No site, o fluxo do paciente passa a ser: especialidade → profissional → tipo de atendimento → dia e horário → dados. Validar antes de implementar.
  - **Validação:** faz sentido, porque cada tipo pode ter duração própria (ex.: avaliação 60 min, sessão 40 min); por isso o tipo precisa vir antes da escolha do dia e do horário.
  - **Solução:**
    - "Atendimento" virou **Especialidade** no cadastro.
    - Cada profissional tem a lista de tipos de atendimento, com nome e duração média.
    - Fluxo do site conforme o pedido; se o profissional tiver um único tipo, essa etapa é pulada.
    - Recepção, remarcação, ficha, lista, mensagens de WhatsApp e arquivo de calendário (.ics) mostram o tipo.
    - O campo **Duração padrão do atendimento** foi removido por ser redundante: a duração vem só dos tipos, e a ocupação da semana passou a ser medida em horas.

- [x] **Formato da clínica: multiprofissional ou espaço individual (1:1)**
  - **Pedido:** numa clínica, cada profissional tem a própria sala, então o mesmo horário (ex.: 9h) pode ficar livre para vários profissionais ao mesmo tempo (formato multiequipe). Para um profissional que atende sozinho no próprio espaço, a relação é 1:1.
  - **Solução:**
    - Nova opção em Ajustes > **Formato de atendimento**.
    - **Multiprofissional:** cada um na própria sala; o mesmo horário fica livre para vários profissionais.
    - **Espaço individual (1:1):** um atendimento ocupa o horário da agenda inteira.
    - A ocupação da semana respeita o formato escolhido.

- [x] **Selo do próximo horário por trás do botão "Editar"**
  - **Problema:** na tela Equipe, o selo verde com o próximo horário livre (ex.: "Próx. Seg, 21/12 08:00") ficava por trás do botão "Editar". A coluna do status era estreita demais para o interruptor e o selo juntos.
  - **Solução:** na tela Equipe, a coluna do status ficou mais larga. O selo cabe inteiro e fica a 28 px do "Editar", quase o mesmo espaço que há entre as informações de horário e o interruptor. Conferido de 821 a 1920 px de largura, inclusive com o texto mais longo possível; no celular, o interruptor, o selo e o "Editar" ficam numa linha, sem encostar. A tela Usuários não mudou, porque lá o selo é curto.

### 3. Ajustes e documentação do sistema

- [x] **Regras e premissas do sistema descritas em Ajustes**
  - **Pedido:** toda funcionalidade, regra e premissa precisa estar descrita em Ajustes, em "Regras e premissas do sistema".
  - **Solução:**
    - Painel com **17 regras** em 4 grupos: agenda e horários, agendamento pelo site, ciclo do agendamento, acesso e segurança.
    - As regras mostram os números atuais do sistema (horários livres, atendimentos a fechar, lembretes pendentes etc.).
    - A recepção também vê o painel, não só o administrador.

### 4. Linguagem e interface

- [x] **Termo "pedidos" trocado por linguagem de clínica**
  - **Pedido:** trocar "pedidos do site" (e outros "pedidos") por um termo mais de clínica, com cara de SaaS.
  - **Solução:** "pedido(s)" virou "solicitação de agendamento" / "agendamento" no site, no login, nos cartões e em Ajustes.

### 5. Publicação

- [x] **Protótipo publicado online, com código versionado**
  - **Pedido:** publicar o protótipo para demonstração, com o código no GitHub.
  - **Solução:**
    - Código no GitHub e site publicado no GitHub Pages: a cada push na branch `main`, uma GitHub Action (`.github/workflows/static.yml`) republica o site sozinha, em cerca de 1 minuto.
    - O `index.html` é o protótipo oficial, na última versão, e abre direto, sem página intermediária.
    - As pastas `fonts/` e `img/` precisam ir junto com o `index.html` no repositório: sem elas o site fica sem a fonte e sem as fotos.

### 6. Site com a identidade da Thayse Cavalcante

- [x] **Site público refeito no modelo do designer**
  - **Pedido:** seguir o template do designer (layout, formato e letra), usar as cores da paleta em hexadecimal, distribuir as fotos da cliente pela página e não parecer feito por IA.
  - **Solução:**
    - Cores tiradas da paleta: simplicidade `#E9E6DF`, estabilidade `#805C44`, essência `#E2D6C0`, crescimento `#776E4F` e base segura `#5C4942`.
    - Uma família de letra (Outfit), hospedada no próprio site, sem depender do Google Fonts.
    - Abertura com a foto dela em tela cheia e o cartão do template; disco com o próximo horário livre real da agenda.
    - **A estante:** as 5 cores da paleta viram lombadas de livro; no computador, a rolagem tira um livro de cada vez da prateleira. É o movimento próprio deste site.
    - Seções: atendimentos, como é a primeira sessão, sobre a Thayse, dúvidas e agendamento.
    - Animações leves, com entradas diferentes por seção; com "reduzir movimento" ligado no aparelho, tudo aparece parado.

- [x] **Palavras das lombadas cortadas na estante**
  - **Problema:** no computador, as palavras escritas na vertical em cada livro ficavam cortadas no fim, em telas mais baixas (ex.: notebook de 650 px de altura).
  - **Solução:** o tamanho da letra passou a depender também da altura da tela, não só da largura. Conferido em 10 tamanhos de tela: todas as palavras cabem inteiras.

- [x] **Tela de login no formato da referência**
  - **Pedido:** primeiro, tirar os nomes de pacientes da prévia da agenda na tela de login; depois, refazer a tela inteira no formato da imagem de referência (`template/Login Page.jpeg`).
  - **Solução:**
    - Cartão dividido no meio: à esquerda, a frase "Sua **agenda** e seus **atendimentos** online, num lugar só." e a foto da Thayse, com um selo de quantos atendimentos há na agenda do dia (o selo some quando não há nenhum). A prévia com nomes de pacientes saiu.
    - À direita: nome da marca, "Olá, que bom ter você de volta", e-mail, senha com o olho para mostrar, botão Entrar e "Esqueci minha senha".
    - Embaixo, os acessos de demonstração (Recepção e Administrador, sem o e-mail escrito nos botões) e a nota de segurança.
    - Os detalhes da referência nas cores da paleta: listras no canto do cartão, círculo grande e anel com um ponto no fundo.
    - Diferenças da referência: os campos têm rótulo visível acima ("E-mail", "Senha") e a foto real da Thayse entra no lugar da ilustração.
    - No celular e no tablet fica só o formulário; no celular, em tela cheia. O olho da senha tem 44 px nas telas de toque.

- [x] **Ícone de usuário no topo para abrir o login**
  - **Pedido:** colocar no topo do site, de forma suave mas visível, um ícone de usuário que abra o login, para o acesso não ficar só no rodapé.
  - **Solução:**
    - Ícone ao lado de "Agendar sessão", no cartão do topo e na barra fixa. Ao passar o mouse aparece um fundo redondo suave e a etiqueta "Área da equipe".
    - No menu do celular entrou o link "Área da equipe", junto do WhatsApp e do e-mail. O link do rodapé continua.
    - Em telas de até 400 px, o botão do menu mostra só as duas barras, sem a palavra "Menu", para o ícone caber ao lado. O leitor de tela continua lendo "Menu".
    - Conferido de 280 a 1728 px de largura: nada se sobrepõe e os três caminhos abrem o login.

- [x] **Dados e textos da Thayse no sistema**
  - **Pedido:** usar os serviços, os contatos e os textos enviados por ela.
  - **Solução:**
    - Serviços: Psicoterapia Online (adultos) e Supervisão Clínica (TCC e Neuropsicologia).
    - WhatsApp (81) 99757-0698, e-mail cavalcantethaysepsi@gmail.com, Instagram @thaysekcavalcante.psi e CRP 02/20079.
    - Texto de apresentação dela: "Psicologia Online | TCC, Perinatal & Neuropsicologia" e a lista de atendimentos (ansiedade, depressão, TDAH, TOC, orientação parental e Psicologia Perinatal).

- [x] **Cor da marca só com as cores da paleta**
  - **Pedido:** deixar em Ajustes só as opções de cor da paleta dela.
  - **Solução:** três opções (Estabilidade, Crescimento e Base segura). As duas cores claras da paleta ficaram de fora porque o texto branco dos botões ficaria ilegível sobre elas.

### 7. Celular (iPhone e Android)

- [x] **Menu hambúrguer no celular e no tablet**
  - **Pedido:** usar menu hambúrguer no celular; ao abrir e ao fechar, a página deve continuar no mesmo lugar e no mesmo estado de antes.
  - **Solução:**
    - Botão "Menu" no topo e na barra fixa, até 1180 px de largura; acima disso aparecem os links normais.
    - O painel lista as seções numeradas de 01 a 05, o botão "Escolher um horário", o WhatsApp e o e-mail.
    - Enquanto o menu está aberto, a página fica parada; ao fechar, ela volta exatamente ao mesmo ponto, com a estante, as dúvidas abertas e o agendamento no mesmo estado.
    - Testado com toque de dedo em iPhone, Android e tablet (simulados no Chrome): a tela volta idêntica nos 16 casos.

- [x] **Botão "Agendar sessão" cortado na barra fixa**
  - **Problema:** em telas de até 375 px, o botão ficava cortado pela borda direita.
  - **Solução:** até 480 px a barra mostra só o nome e o menu, e o agendar vai para dentro do menu.

- [x] **Tela de login não cabia em 320 px**
  - **Problema:** o e-mail longo dos botões de demonstração deixava a tela mais larga que o celular, e o navegador encolhia a página inteira.
  - **Solução:** o e-mail passou a quebrar de linha quando faltava espaço. Na tela de login nova, os botões de demonstração não mostram mais o e-mail, e a tela cabe em 320 px.

- [x] **Área da equipe confortável no toque**
  - **Problema:** botões menores que 44 px, textos de 10,5 px na barra inferior, campos com letra de 14 px (o iPhone dá zoom ao tocar neles) e a data da agenda cortada em telas estreitas.
  - **Solução:**
    - Só em telas de toque: botões com pelo menos 44 px e campos com 16 px. No computador, a área da equipe continua com a densidade de antes.
    - Textos com no mínimo 11 px.
    - A data da agenda quebra em duas linhas em vez de ser cortada.

---

## 🔵 Roadmap — Versão 2.0

- [ ] **Agenda individual por profissional** 🔵
  - **Ideia:** cada profissional terá acesso à própria agenda para se organizar e acompanhar os atendimentos já marcados e os que forem surgindo.
  - **Status:** planejado para um futuro próximo; fora do escopo da versão atual.
