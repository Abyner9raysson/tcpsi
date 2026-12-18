# Thayse Cavalcante · Agendamento online (protótipo)

Site e sistema de agendamento da psicóloga Thayse Cavalcante (CRP 02/20079): psicoterapia online para adultos e supervisão clínica em TCC e Neuropsicologia. O sistema também serve para clínicas com vários profissionais (formato multiprofissional), mas este demo vem configurado como espaço individual (1:1).

- **Site público:** o paciente escolhe o tipo de atendimento → dia e horário → dados, e envia a solicitação pelo WhatsApp. As etapas de especialidade e profissional só aparecem quando há mais de uma opção.
- **Área da equipe:** agenda (dia, semana, mês e lembretes), lista de agendamentos, equipe, usuários e ajustes, com as regras e premissas do sistema descritas em Ajustes.

## Como abrir

Abra o arquivo `index.html` no navegador. Não precisa de instalação. A fonte (`fonts/`) e as fotos (`img/`) precisam estar ao lado do `index.html`. Na publicação, envie as duas pastas junto.

Acessos de demonstração (aparecem na tela de login):

| Perfil | Email | Senha |
|---|---|---|
| Administrador | admin@thaysecavalcante.com.br | Admin@2026 |
| Recepção | recepcao@thaysecavalcante.com.br | Recepcao@2026 |

Os agendamentos são fictícios e ficam salvos só no navegador (localStorage). Em Ajustes, "Restaurar demonstração" volta tudo ao estado inicial.

## Arquivos

- `index.html`: site público, login e área da equipe
- `fonts/outfit-latin-wght.woff2`: fonte Outfit (OFL 1.1), auto-hospedada
- `img/`: fotos da Thayse em tamanho para web (originais em `referencia/`)
- `referencia/` e `template/`: material de marca e modelo de layout (não são carregados pela página)

## Melhorias

O histórico de melhorias aplicadas e a serem aplicadas está em [MELHORIAS.md](MELHORIAS.md).
