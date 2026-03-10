 Tetris Stack - Sistema de Fila de PeçasEste projeto faz parte do desenvolvimento do jogo Tetris Stack pela ByteBros, uma desenvolvedora focada no ensino de lógica e programação. O objetivo é implementar e validar a estrutura de controle das "peças futuras" utilizando os conceitos fundamentais de Estrutura de Dados.

 Descrição do ProjetoO programa simula a lógica de uma fila de espera para as próximas peças que entrarão no jogo. O desenvolvedor é responsável por garantir que as operações de entrada (enqueue), saída (dequeue) e visualização funcionem corretamente através de uma interface de terminal.

 FuncionalidadesInicialização: O sistema inicia com uma fila preenchida por 5 peças aleatórias.Jogar Peça (Dequeue): Remove a peça que está na frente da fila (a próxima a ser usada).Inserir Peça (Enqueue): Adiciona uma nova peça ao final da fila, respeitando o limite de espaço.Visualização em Tempo Real: Exibe o estado atual da fila (tipo e ID da peça) após cada ação.

 🛠️ Especificações TécnicasAtributos da PeçaCada peça é tratada como um objeto (struct) contendo:nome: Caractere representando o formato ('I', 'O', 'T', 'L').id: Inteiro único gerado sequencialmente.Conceitos de Programação AplicadosLinguagem C: Implementação de lógica de baixo nível.Fila Circular: Uso eficiente de arrays para evitar deslocamento desnecessário de memória.Structs e Arrays: Organização de dados compostos.Modularização: Divisão do código em funções específicas (gerarPeca, enqueue, dequeue).

 📋 Exemplo de Uso (Interface)O programa opera via menu numérico no console:CódigoAção1Jogar peça (Remover da frente)2Inserir nova peça (Adicionar ao fim)0Sair do sistemaSaída esperada:Fila de peças: [T 0] [O 1] [L 2] [I 3] [I 4]
 
 ⚙️ Requisitos de CódigoLegibilidade: Variáveis com nomes descritivos.Documentação: Código inteiramente comentado explicando a lógica da fila circular.Usabilidade: Interface clara para interação do usuário.
