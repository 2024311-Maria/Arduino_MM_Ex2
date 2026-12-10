# Ossos
por Maria Carrilho (nº 2024311) e Marisa Filipe (2024338) turma 3J.

## 1. Conceito / Motivação
Um objeto que imita o movimento do corpo humano quando o utilizador se mexe, para manipular o movimento dum esqueleto de acordo com uma temática da unidade curricular de Projeto em Artes, Tecnologias e Multimédia I.


- **Porquê este objeto?** -
De acordo com a pesquisa feita para a unidade curricular de Projeto em Artes, Tecnologias e Multimédia I, tiramos interesse nos objetos artísticos em movimento e ficamos interessadas em como podíamos recriar movimento através da computação fisica.


- **Para quem?** -
Este objeto foi concebido para o espectador de uma instalação artística no âmbito da unidade curricular de Projeto em Artes, Tecnologias e Multimédia I.


- **O que deve provocar em quem o usa?** -
Em contexto instalativo, o objeto pretende provocar estranheza perante a mímica do utilizador.


## 2. Referências

Taiki Yokote - Until You Become Soil (2024). [Link](https://www.tiktok.com/@artvangarde/video/7706102663498272032?is_from_webapp=1)
- Movimento que aparenta ser natural, estrutura robótica e revestimento de pelo natural com alguma estranheza.

Vadim Gordeev (Série de Obras Mecânicas). 
[Link](https://www.tiktok.com/@artvangarde/video/7687585362658479392) + [Instagram do artista](https://www.instagram.com/avangardeev/)
- Fragilidade robótica e material, movimento minucioso mecânico, fios assumidos como parte da estrutura.

Gilbert Peyre - J'ai Froid (1998) / Haltérophile (1987-1990). ["J'ai Froid" - Filme 2007](https://www.youtube.com/watch?v=dsQbudf5pis) + ["Haltérophile"](https://www.youtube.com/watch?v=f9SxXbK72WA)
- Movimento circular complexo e inteligente e estrutura mecânica complexa.

Sustentam o conceito como referência através de decisões relativas à estrutura e revestimento, relacionando o movimento a uma poética visual.

 
## 3. Inputs/outputs

- **Input** - 
A câmara do computador lê o corpo do utilizador e analisa o movimento do braço direito. De forma alternativa, pode ser movido por um potenciómetro.

- **Output** -
Replica o movimento do braço direito do utilizador. Move-se conforme o ângulo do ombro e cotovelo do utilizador.

## 4. Esquema do circuito


 
## 5. MCU + Algoritmo

>**Se** detecta um corpo

>**Então** rastreia o braço direito

>**Senão** não faz nada

#### Funcionamento: 

- Python
O programa utiliza a webcam e o MediaPipe para detetar o braço direito e calcular os ângulos do ombro e do cotovelo. Envia esses valores ao Arduino pela porta série, a **115200 baud**, e apresenta os ângulos no ecrã. Para terminar, prima ```q```. A porta do Arduino deve ser indicada ao iniciar o programa; a câmara usada por defeito é a primeira disponível.


- C++
O Arduino recebe pela porta série os ângulos enviados pelo programa Python, no formato ```ângulo_do_ombro,ângulo_do_cotovelo```. Cada valor tem de estar entre 0° e 180°. Quando os dois valores são válidos, o Arduino move os servomotores ligados aos **pinos 9 e 6**. Ao iniciar, posiciona ambos em **90°**. Linhas incompletas, valores inválidos ou mensagens demasiado longas são ignorados.

#### Calibração
Valores lidos: Ângulo do ombro e cotovelo - entre 0° e 180°
Limiares escolhidos: Servos posicionados em 90º


### Código

#### - Python

 A função ```calculate_angle``` calcula o ângulo no ponto ```vertex```, entre os outros dois pontos. Ajusta as coordenadas dos pontos às dimensões da imagem e usa operações matemáticas para obter o ângulo em graus. O resultado é arredondado. Se não for possível calcular o ângulo, devolve ```None```.

A função ```main``` lê a porta do Arduino e o índice da câmara indicados ao iniciar o programa. Abre a comunicação série a **115200 baud**, espera que o Arduino inicie e liga a webcam. O MediaPipe deteta o ombro, o cotovelo, o pulso e a anca direitos. Quando esses pontos estão suficientemente visíveis, o programa calcula os ângulos do ombro e do cotovelo.

Os ângulos são enviados ao Arduino numa linha de texto, separados por uma vírgula. O ângulo do cotovelo é ajustado com a operação ```180 - ângulo```. O programa também mostra os ângulos e os pontos detetados na imagem da câmara. Prima ```q``` para sair; ao terminar, a câmara e as janelas são fechadas.

#### - C++

A função ```parseAngle``` converte o texto recebido num número inteiro. Rejeita texto vazio, valores com caracteres extra e números fora do intervalo de 0 a 180 graus. Se o valor for válido, guarda o ângulo na variável indicada e devolve true.

A função ```applyAngles``` procura uma vírgula que separa os valores do ombro e do cotovelo. Divide a linha nesse ponto e verifica se os dois valores são válidos. Se forem, move os servomotores para os ângulos indicados. Se faltar a vírgula ou algum valor for inválido, os servos não se movem.

A função ```setup``` inicia a **comunicação série a 115200 baud**, liga os servos aos **pinos 9 e 6** e coloca ambos na posição de **90 graus** quando o Arduino é iniciado.

A função ```loop``` lê os dados recebidos pela porta série até encontrar o fim de uma linha, indicado por ```\n```. Ignora ```\r```, permitindo trabalhar com diferentes formatos de fim de linha. Quando recebe uma linha completa, processa os ângulos, exceto se a mensagem ultrapassar o tamanho do buffer. Depois, prepara o buffer para receber a próxima linha.

## 6. Referências técnicas
Servo Motor Basics with Arduino. [Link](https://docs.arduino.cc/learn/electronics/servo-motors/)
- Biblioteca da programação do servo

The Cat Communication Robot. [Link](https://fabacademy.org/2025/labs/benfica/students/daniel-osika/WEEK12-13/)
- Ajudou no desenvolvimento do conceito e a simplificar dependências de estruturas.

MediaPipe. [Link](https://chuoling.github.io/mediapipe/)
 
## 8. Registo do protótipo 

## 9. Processo

## 10. Uso de IA
O processo ocorreu com a ajuda do professor André Rocha e o Copilot integrado no VSCode.
Com os conhecimentos do professor, escreveu-se um prompt para a IA criar um script de Python com resurso a MediaPipe. Segundamente, escreveu um script em C++ onde executa as ações.

A IA foi também usada para a correção de erros e a explicação dos mesmos para melhor compreensão do código.

---
> Trabalho efetuado por Maria Carrilho, nº 2024311, e Marisa Filipe, nº 2024338, em âmbito da disciplina de Design de Inovação, exercício de Computação Física final.
