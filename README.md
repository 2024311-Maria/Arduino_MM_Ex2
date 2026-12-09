# Conceito
Um objeto que imita o movimento do corpo humano quando o utilizador se mexe, para manipular o movimento dum esqueleto de acordo com uma temática da unidade curricular de Projeto em Artes, Tecnologias e Multimédia I.


- **Porquê este objeto?** -
De acordo com a pesquisa feita para a unidade curricular de Projeto em Artes, Tecnologias e Multimédia I, tiramos interesse nos objetos artísticos em movimento e ficamos interessadas em como podíamos recriar movimento através da computação fisica.


- **Para quem?** -
Este objeto foi concebido para o espectador de uma instalação artística no âmbito da unidade curricular de Projeto em Artes, Tecnologias e Multimédia I.


- **O que deve provocar em quem o usa?** -
Em contexto instalativo, o objeto pretende provocar estranheza perante a mímica do utilizador.


## Referências

Taiki Yokote - Until You Become Soil (2024). [Link](https://www.tiktok.com/@artvangarde/video/7706102663498272032?is_from_webapp=1)
- Movimento que aparenta ser natural, estrutura robótica e revestimento de pelo natural com alguma estranheza.

Vadim Gordeev (Série de Obras Mecânicas). 
[Link](https://www.tiktok.com/@artvangarde/video/7687585362658479392) + [Instagram do artista](https://www.instagram.com/avangardeev/)
- Fragilidade robótica e material, movimento minucioso mecânico, fios assumidos como parte da estrutura.

Gilbert Peyre - J'ai Froid (1998) / Haltérophile (1987-1990). ["J'ai Froid" - Filme 2007](https://www.youtube.com/watch?v=dsQbudf5pis) + ["Haltérophile"](https://www.youtube.com/watch?v=f9SxXbK72WA)
- Movimento circular complexo e inteligente e estrutura mecânica complexa.

Sustentam o conceito como referência através de decisões relativas à estrutura e revestimento, relacionando o movimento a uma poética visual.

 
## Inputs/outputs

- **Input** - 
A câmara do computador lê o corpo do utilizador e analisa o movimento do braço direito. De forma alternativa, pode ser movido por um potenciómetro.

- **Output** -
Replica o movimento do braço direito do utilizador. Move-se conforme o ângulo do ombro e cotovelo do utilizador.

## Esquema do circuito


 
## Algoritmo

>**Se** detecta um corpo

>**Então** rastreia o braço direito

>**Senão** não faz nada


A cada chamada de ```loop()```, o código verifica se há dados disponíveis na serial. Enquanto houver dados, lê os caracteres um a um:

1. Ignora o ```\r```
2. Quando encontra o ```\n```, trata os dados como uma linha: se não exceder o buffer = termina  string com ```\0``` e chama o ```applyAngles()```
3. Depois, zera o tamanho e o indicador de excesso
4. Para qualquer outro carácter, guarda-o no buffer se houver espaço. Se estiver cheio, marca a linha como excedida; a linha será descartada quando chegar o ```\n```
5. Quando não há mais caracteres disponíveis, o ```loop()``` termina.
6. O Arduino chama ```loop()``` novamente e continua.

## Código
?

 
## Referências técnicas
Servo Motor Basics with Arduino [Link](https://docs.arduino.cc/learn/electronics/servo-motors/)
- Biblioteca da programação do servo

The Cat Communication Robot [Link](https://fabacademy.org/2025/labs/benfica/students/daniel-osika/WEEK12-13/)
- Ajudou no desenvolvimento do conceito e a simplificar dependências de estruturas.

 
## Fotografias e vídeo


---
> Trabalho efetuado por Maria Carrilho, nº 2024311, e Marisa Filipe, nº 2024338, em âmbito da disciplina de Design de Inovação, exercício de Computação Física final.
