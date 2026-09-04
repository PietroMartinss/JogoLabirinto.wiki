# Wiki — Labirinto: A Magia do Tempo

## 1. Conceito do Jogo

O projeto será uma adaptação do filme *Labirinto: A Magia do Tempo*, com foco na passagem pelo labirinto e na busca por Toby.

O jogador controlará Sarah em um cenário 3D e terá como objetivo encontrar a saída do labirinto. Durante o percurso, um monstro circulará pelo cenário seguindo uma rota simples. O jogador deverá evitar ser alcançado enquanto procura o caminho correto.

A proposta é criar uma experiência curta e simples, mantendo a referência ao filme e utilizando os principais conceitos de desenvolvimento de jogos exigidos no projeto.

Antes da fase jogável, uma introdução apresentará de forma resumida a situação da história: Sarah precisa atravessar o labirinto para chegar ao seu objetivo e recuperar Toby.

---

## 2. Estrutura e Gameplay

O jogo será dividido em uma cena de menu inicial, uma introdução, a cena principal do labirinto e uma cena de créditos.

Na cena jogável, o jogador poderá se movimentar pelo labirinto utilizando teclado e controlar a câmera pelo mouse. Também será possível pular para superar pequenos obstáculos do cenário.

O principal desafio será o monstro. Ele terá um comportamento simples, percorrendo pontos definidos do labirinto. Caso alcance o jogador, uma vida será perdida e o jogador retornará ao início ou a um ponto definido da fase.

O jogador começará com três vidas. Caso consiga chegar à saída, Sarah recuperará Toby e a partida será concluída com sucesso. Caso o jogador perca todas as vidas, a cena de créditos será exibida e, ao final, o jogo retornará ao menu inicial para permitir uma nova tentativa.

A porta da saída será um dos elementos interativos do cenário. O jogador deverá se aproximar dela e utilizar uma interação para abri-la e concluir a fase.

---

## 3. Esboço da Cena Jogável

A fase será composta por um labirinto pequeno, com corredores, paredes, alguns obstáculos, o monstro e a porta de saída.

Representação simplificada:

<img width="1118" height="756" alt="labirinto" src="https://github.com/user-attachments/assets/7c947ee9-d4fd-4f71-ad5d-1b489f34e289" />

O cenário poderá ser simples, utilizando principalmente formas geométricas para as paredes e objetos necessários para a gameplay. A iluminação será utilizada para criar a ambientação do labirinto e também destacar áreas importantes, como a saída.

---

## 4. Aplicação dos Conceitos de Desenvolvimento

Os conceitos exigidos serão incorporados diretamente nas mecânicas do jogo.

A **interação via teclado e mouse** será utilizada para movimentação, pulo, controle da câmera e interação com a porta de saída.

As **colisões** serão utilizadas para impedir que o personagem atravesse as paredes e outros elementos do cenário, além de detectar o contato entre o jogador e o monstro.

A **física** será aplicada principalmente ao personagem, utilizando Rigidbody, gravidade e movimento vertical para permitir o pulo e as quedas. Dessa forma, o personagem terá comportamento físico dentro do cenário.

As **junções** serão utilizadas na porta da saída. A porta será ligada à estrutura por meio de uma junção do tipo Hinge Joint, permitindo que ela gire como uma porta real quando for aberta.

O **Raycast** será utilizado no sistema de interação. Ao olhar para a porta a uma determinada distância, o Raycast identificará o objeto e permitirá que o jogador pressione a tecla de interação para abri-la.

A **iluminação** será utilizada para construir a atmosfera do labirinto, iluminar os corredores e destacar áreas importantes da fase.

A **Orientação a Objetos** será aplicada na organização dos scripts do projeto. Os diferentes elementos, como jogador, monstro, porta, sistema de vidas e controle geral do jogo, terão suas próprias classes ou componentes, cada um responsável por uma parte do funcionamento do jogo.

