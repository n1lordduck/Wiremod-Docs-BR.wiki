# ❓ O que são inputs e outputs?

Os inputs/outputs são conceitos fundamentais para o Wiremod, ao entender a lógica deles, ficará mais fácil de entender outros componentes e ferramentas.

Eles se baseiam em entrada de valores (inputs) e saída de valores (outputs), não são conceitos exclusivos do Wiremod, diversas áreas da tecnologia já usam esse modelo para explicar melhor a relação de componentes, alguns exemplos da vida real de inputs e outputs:

- teclado e mouse entregam valores para o computador (logo, são inputs)
- monitor e dispositivos de sons emitem valores (logo, são outputs)

Todas as ferramentas se baseiam neste conceito, o Wiremod dispobiliza botões, teclados, detectores, etc, que dão valores para outros dispositivos (inputs), mas também disponibiliza telas, sons, luzes que disponibilizam valores/efeitos para fora (outputs).

Ambos os conceitos podem ser utilizados:

- um botão que dá um valor output para o input de uma lâmpada que faz ela acender
- um teclado que dá um output de texto para um input de uma tela pra mostrar o que o usuário digita

entre outros.

Esse conceito é solidificado e ficará mais fácil com o aprendizado com o Wiremod, vamos ver alguns exemplos.

## 🔨 Exemplos - Wire lamp

Vamos dizer que temos um botão e uma luz do wire, utilizando a nossa ferramenta "wire", podemos ver que a luz contêm um input chamado "On", interpretando, significa quando que a luz estará ligada ou desligada.

![Wiremod light inputs](https://raw.githubusercontent.com/n1lordduck/Wiremod-Docs-BR/refs/heads/main/imgs/wire_light_inputs.png)

No wiremod, 1 e 0 representa os estados de "Ligado/Desligado" ou "Verdadeiro/Falso" ou "Encontrado", depende do que você estiver fazendo, mas no geral, é sempre ligado ou desligado.

Vamos spawnar um botão, quando ativamos ele, podemos ver que ele mostra o output "1", dizendo que está ligado.
(Podemos ver isso SEM usar a ferramenta wire)

![Wiremod button outputs](https://raw.githubusercontent.com/n1lordduck/Wiremod-Docs-BR/refs/heads/main/imgs/wire_button_outputs.png)

Nesta lógica, podemos conectar o input "On" da luz com o output do botão, e fazer a luz funcionar.

O resultado é justamente isso, quando apertamos o botão e transmitimos o output 1 para o input "On" da luz, ela liga.

![Wiremod light on](https://raw.githubusercontent.com/n1lordduck/Wiremod-Docs-BR/refs/heads/main/imgs/button_lamp_on.jpg)
![Wiremod light off](https://raw.githubusercontent.com/n1lordduck/Wiremod-Docs-BR/refs/heads/main/imgs/button_lamp_off.jpg)

Inputs e Outputs resumem todos os componentes do wiremod, entendendo e interpretando ele faz você aprender e fazer tudo que precisar.
