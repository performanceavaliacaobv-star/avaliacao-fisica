# Avaliação Física — Academia Performance (GitHub Pages)

Versão portável do sistema: página web autônoma que fala direto com o
Firebase Authentication (e-mail/senha) e o Firestore do projeto
`sistema-de-avaliacao-a5886`, com o firebaseConfig embutido. Não depende
de servidor próprio no dia a dia.

## Publicação

1. Gere o pacote estático (um único `index.html` com CSS/JS embutidos)
   a partir do build do sistema e publique no repositório
   `avaliacao-fisica` da conta `performanceavaliacaobv-star`
   (GitHub Pages), ficando em
   `performanceavaliacaobv-star.github.io/avaliacao-fisica/`.
2. No console do Firebase, em **Authentication → Configurações →
   Domínios autorizados**, adicione
   `performanceavaliacaobv-star.github.io`.
3. Em **Firestore Database → Regras**, cole o conteúdo de
   `firestore.rules` (o mesmo texto fica dentro do sistema, em
   Configurações → Banco de dados → Copiar regras) e toque em
   **Publicar**. Publique as regras novas (versão 2026-12-22.4) junto
   ou antes da página nova: com as regras antigas, salvar aluno e o
   login da área do aluno são recusados pelo banco.
4. Abra o sistema: numa instalação zerada aparece a aba **Criar
   administrador**; crie o administrador com e-mail e senha. Depois de
   instalado, a aba some e a tela de entrada fica com **Entrar**
   (equipe, e-mail/senha) e o botão **Área do aluno** (CPF + data de
   nascimento).
5. A migração dos dados atuais (aluno e avaliação da base antiga) é
   feita uma única vez pelo espaço do sistema, logado como
   administrador, em Configurações → Banco de dados → Migrar dados
   atuais. Depois disso, o GitHub Pages e o espaço enxergam a mesma
   base no Firestore.

## Segurança

- Sem login: nenhum acesso aos dados; só a leitura do documento de
  instalação, para a tela de entrada saber se o sistema já foi
  instalado e esconder o "Criar administrador".
- Só quem tem perfil ativo em `usuarios/{uid}` acessa dados.
- Administrador: tudo, incluindo Configurações (alunos, personais,
  logo, banco de dados).
- Personal: lê todos os alunos; cadastra os próprios e só
  edita/avalia os dele; não acessa Configurações nem escreve em
  usuários/configurações. Personal desativado não acessa dados.
- Aluno (área do aluno): ao salvar o cadastro com CPF + data de
  nascimento, uma conta própria é criada automaticamente e vinculada
  ao aluno. Ele só lê a própria avaliação, evolução, fotos e treino, e
  só escreve no próprio checklist de treino (correção/exclusão só no
  mesmo dia). Trocar CPF/nascimento gera acesso novo e revoga o
  anterior; aluno desativado não entra. CPF é único no banco
  (índice `cpfs/{cpf}`) e fica em documento privado
  (`cpfAlunos/{alunoId}`): só administrador e personal responsável
  leem o CPF — ele nunca vai no documento do aluno, que a equipe
  inteira lê.
