EXERCÍCIO JAVASCRIPT – FUNÇÕES E DOM

1) Função mostrarNome()
- Deve pegar o valor digitado no input (id="nomeInput")
- Se estiver vazio, mostrar uma mensagem de erro
- Se tiver nome, atualizar o texto do parágrafo (id="mensagem")
- Exemplo:
  "Olá, João! Seja bem-vindo 😊"

Conceitos usados:
- document.getElementById
- .value
- .innerText

------------------------

2) Função mudarCor()
- Deve mudar a cor do texto do parágrafo (id="mensagem")
- Pode alternar entre duas cores (ex: azul e vermelho)
- Dica: usar style.color

Conceitos usados:
- style
- condição if/else

------------------------

3) Função incrementar()
- Deve aumentar o número do contador
- O valor está dentro do span (id="contador")
- Converter texto para número antes de somar

Conceitos usados:
- Number()
- innerText
- variável global ou local

------------------------

4) Função resetar()
- Deve:
  - zerar o contador
  - limpar o input
  - restaurar a mensagem inicial
  - voltar a cor original

Conceitos usados:
- manipulação de DOM
- reutilização de lógica
- estado inicial

------------------------

DESAFIO EXTRA:
- Impedir contador negativo
- Mostrar alert se o nome tiver menos de 3 letras
- Usar uma variável global para o contador
