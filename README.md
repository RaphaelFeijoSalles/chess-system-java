# Chess System Java

![Java](https://img.shields.io/badge/Java-OOP-E76F00?logo=openjdk)

Jogo de xadrez para terminal, desenvolvido como exercício de programação orientada a objetos e modelagem de regras de domínio.

## Conceitos aplicados

- Encapsulamento e composição para tabuleiro, posições e peças.
- Herança e polimorfismo para movimentos específicos de cada peça.
- Validação de jogadas, alternância de turnos, xeque e xeque-mate.
- Regras especiais implementadas no código: roque, en passant e promoção.
- Exceções próprias de domínio e interface de console separada.

## Executar

Com o JDK instalado, a partir da raiz do repositório (Linux/macOS/Git Bash):

```bash
mkdir -p out
javac -encoding UTF-8 -d out $(find src -name '*.java')
java -cp out application.Main
```

Alternativamente, importe `src` em uma IDE Java e execute `application.Main`. Utilize um terminal compatível com a apresentação de cores.

## Código

- [application](src/application): entrada e interface.
- [boardgame](src/boardgame): abstrações do tabuleiro.
- [chess](src/chess): regras da partida e peças.

Exercício educacional; a compilação e a cobertura integral das regras não foram revalidadas nesta revisão documental.

**Autor:** [Raphael Feijó Salles](https://github.com/RaphaelFeijoSalles).
