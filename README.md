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
   **Publicar**.
4. Abra o sistema, toque em **Criar administrador** e crie o
   administrador com e-mail e senha (só funciona no primeiro acesso).
5. A migração dos dados atuais (aluno e avaliação da base antiga) é
   feita uma única vez pelo espaço do sistema, logado como
   administrador, em Configurações → Banco de dados → Migrar dados
   atuais. Depois disso, o GitHub Pages e o espaço enxergam a mesma
   base no Firestore.

## Segurança

- Sem login: nenhum acesso ao banco.
- Só quem tem perfil ativo em `usuarios/{uid}` acessa dados.
- Administrador: tudo, incluindo Configurações (alunos, personais,
  logo, banco de dados).
- Personal: lê todos os alunos; cadastra os próprios e só
  edita/avalia os dele; não acessa Configurações nem escreve em
  usuários/configurações. Personal desativado não acessa dados.
