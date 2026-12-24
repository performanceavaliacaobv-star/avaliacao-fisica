# Academia Performance — Avaliação (nova versão, GitHub Pages)

Nova versão do sistema, que **substitui a antiga no mesmo link e no
mesmo banco**: Firebase/Firestore do projeto
`sistema-de-avaliacao-a5886` (o mesmo do sistema antigo), com o
firebaseConfig embutido (endereço público, não é senha). Página única
e autônoma (`index.html`, CSS/JS embutidos, Firebase pela CDN oficial
do Google). Não depende de servidor próprio.

**Nenhum dado existente é apagado ou sobrescrito.** Administrador,
personal, alunos, avaliações, planos, fotos e área do aluno atuais
continuam nas mesmas coleções e campos e aparecem na nova versão.

## Publicação (substituindo o antigo)

1. **Regras primeiro (ou junto):** no console do Firebase, em
   **Firestore Database → Regras**, cole o conteúdo de
   `firestore.rules` (**versão 2026-12-24.1**) e toque em
   **Publicar**. O mesmo texto fica dentro do sistema em
   Configurações → Banco de dados → **Copiar regras**.
   As regras novas são as antigas (2026-12-22.4) + só o necessário
   para as coleções novas — publicar não apaga dado nenhum.
2. **Página:** publique este `index.html` no repositório
   `avaliacao-fisica` da conta `performanceavaliacaobv-star`
   (GitHub Pages), substituindo o `index.html` antigo, ficando em
   `performanceavaliacaobv-star.github.io/avaliacao-fisica/`.
   Guarde o pacote antigo como backup antes de substituir.
3. Confira em **Authentication → Configurações → Domínios
   autorizados** que `performanceavaliacaobv-star.github.io` está
   autorizado (já estava para o sistema antigo).
4. Abra o link: como o sistema já está instalado
   (`configuracoes/instalacao` existe), **não aparece "Criar
   administrador"** — a tela fica com **Entrar** (equipe,
   e-mail/senha), **Área do aluno** (CPF + data de nascimento) e
   **Quero me cadastrar** (link de cadastro, também em `#cadastro`).
   Entre com o administrador e o personal já criados e confira
   aluno/avaliação existentes.

## O que a nova versão tem

Dashboard (contadores, pendentes, vencimentos, reavaliações,
frequência, feedbacks), cadastro de personal pelo administrador
(foto, especialidade, CREF, ativo/inativo), alunos com busca/filtros
e link de cadastro (pendente → aprovar/recusar), anamnese, avaliação
com protocolos (Jackson-Pollock 3/7, Guedes, Faulkner,
bioimpedância, manual/IMC), medidas, pressão arterial, fotos de
evolução, evolução com gráficos, treino por dia da semana, padrões
de treino reutilizáveis, catálogo de exercícios com busca por
apelido, Treino do Dia do aluno com cargas, cronômetro de descanso e
feedback, vencimentos com cobrança no WhatsApp, frequência,
relatório com a marca (imprimir/salvar PDF), tema claro/escuro e a
marca Academia Performance (logo dourada, 24h seg–sáb, domingo
8h–14h, Rua do Tucum nº 48, @academiaperformance_ct).

## Banco de dados: compatibilidade

Coleções antigas, sem mudança de nome nem de campo:
`usuarios/{uid}`, `configuracoes` (instalacao/sistema),
`alunos`, `avaliacoes` (anamnese e protocolos dentro de
`dadosJson`, como antes), `planos` (treinos dentro de `dadosJson`;
o dia da semana vai num campo novo `weekday` dentro de cada treino,
que a versão antiga ignora), `fotos`, `imagens`,
`checklistTreinos` (cargas dentro de `exerciciosJson`),
`cpfAlunos`, `cpfs`, `transferencias`.

Coleções **novas** (aditivas, criadas só quando usadas):
`cadastrosPendentes` (link de cadastro), `padroesTreino`,
`feedbacksTreino`, `vencimentos`, `frequencia`, `anamneses`
(anamnese atual; a antiga dentro da avaliação continua valendo).

Campos opcionais novos: em `alunos`, `mensalidadeCentavos`,
`proximoVencimento`, `origemCadastro`; em `cpfAlunos`,
`codigoAcesso` (código exibido só para administrador e personal
responsável). Migração: nenhuma necessária; nada é reescrito ao
abrir.

## Segurança

- Sem login: só a leitura de `configuracoes/instalacao` (para
  esconder o "Criar administrador") e a **criação** de um cadastro
  pendente pelo link (sem CPF, campos/tamanhos travados nas regras;
  ninguém sem perfil lê os pendentes).
- Só perfil ativo em `usuarios/{uid}` acessa dados da equipe.
  Administrador: tudo, incluindo Configurações e cadastro de
  personal. Personal: lê os alunos, mas só cadastra/edita/avalia os
  dele; não vê Configurações nem escreve em usuários/configurações.
  Aluno de outro personal aparece sem CPF, código, telefone e e-mail
  na tela — e o CPF nem chega ao aparelho dele (documento privado).
- CPF nunca no documento do aluno: fica em `cpfAlunos/{alunoId}`
  (só administrador e personal responsável leem) com índice de
  unicidade `cpfs/{cpf}`.
- Aluno (CPF + nascimento): conta própria vinculada por
  `acessoUid`; só lê os próprios dados (avaliação, evolução, fotos,
  treino, vencimento, frequência) e só escreve no próprio checklist,
  cargas e feedback (correção só no mesmo dia). Aluno desativado não
  acessa nada. Trocar CPF/nascimento gera acesso novo e revoga o
  anterior.
- Recomendado: ativar **App Check** no Firebase para frear abuso do
  link público de cadastro, e manter backup do pacote antigo.
