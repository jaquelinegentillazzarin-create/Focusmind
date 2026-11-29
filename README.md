# FocusMind

O FocusMind é um protótipo acadêmico de UX/UI para ajudar estudantes a organizar a rotina de estudos, dividir o trabalho em tarefas e acompanhar o próprio progresso. O app também inclui lembretes de hábitos simples e um check-in de bem-estar.

- [Abrir o app no GitHub Pages](https://jaquelinegentillazzarin-create.github.io/Focusmind/)
- [Abrir o protótipo no Figma](https://www.figma.com/proto/LP2uqD9nVXEWrimvxvc8Pe/FocusMind-%C2%B7-C%C3%B3pia-edit%C3%A1vel)

## Problema e público

O projeto foi pensado para estudantes que conciliam matérias, prazos e outras responsabilidades. Quando as tarefas ficam dispersas, pode ser difícil decidir o que estudar primeiro e perceber o que já foi concluído. O FocusMind reúne a rotina de estudos em um só lugar e incentiva pausas sem tirar o foco da atividade principal.

## Fluxo principal

1. Na tela inicial, selecione **Começar** e preencha o cadastro de demonstração, ou escolha **Já tenho uma conta** para acessar o formulário de entrada.
2. Em **Hoje**, veja o resumo da rotina, as tarefas e os atalhos para hábitos e check-in.
3. Em **Tarefas**, selecione **Nova tarefa**, informe o título, a matéria, a duração estimada e a prioridade, e salve. Marque a atividade como concluída quando terminar.
4. Em **Progresso**, veja o resumo de tempo e hábitos. Em **Check-in**, escolha como está se sentindo e registre uma nota opcional.

## Decisões de UX e UI

- **Navegação.** A barra inferior mantém Hoje, Tarefas, Check-in e Progresso à mão. O formulário de nova tarefa abre a partir de Tarefas e volta à lista após salvar.
- **Paleta e hierarquia.** O sistema visual do Figma usa azul para foco e ações, verde para progresso e hábitos, e roxo para destaques. Fundos claros e cartões agrupam informações relacionadas.
- **Tipografia e componentes.** A tipografia Inter, os botões e os estados da navegação seguem o sistema visual do Figma. Títulos, rótulos e ações principais têm hierarquia visual consistente.
- **Acessibilidade.** A navegação combina ícones e rótulos, e os botões principais têm área de toque de pelo menos 52 px na versão web. As prioridades são identificadas por texto além da cor.
- **Adaptação de tela.** A versão web ocupa a largura disponível em celulares. Em telas maiores, o app fica centralizado em uma coluna de até 520 px.

## Versão publicada

O site usa HTML, CSS e JavaScript. A versão publicada simula cadastro e login e salva dados de demonstração no navegador, por meio de `localStorage`. Use dados fictícios ao testar. O gráfico semanal inclui valores ilustrativos.

Para experimentar o fluxo, abra o link do GitHub Pages e crie uma tarefa de exemplo.
