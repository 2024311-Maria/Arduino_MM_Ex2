# Ossos
por Maria Carrilho (nº 2024311) e Marisa Filipe (2024338) turma 3J

## 1. Conceito / Motivação
Este projeto consiste num objeto desenvolvido no âmbito da unidade curricular de Projeto em Artes, Tecnologias e Multimédia I, onde este imita o movimento do corpo humano em tempo real, manipulando a movimentação de um esqueleto de acordo com a temática trabalhada na disciplina.


- **Porquê este objeto?** -
A partir da pesquisa realizada na unidade curricular, despertou-nos o interesse por objetos artísticos cinéticos e pela forma como podemos recriar o movimento através da computação física.


- **Para quem?** -
O objeto foi concebido para o espectador de uma instalação artística.


- **O que deve provocar?** -
Em contexto instalativo, procura gerar uma sensação de estranheza perante a mímica dos gestos do utilizador.




## 2. Referências

As referências abaixo sustentam o conceito do projeto, orientando decisões de estrutura e revestimento e ligando o movimento a uma poética visual:

Taiki Yokote - Until You Become Soil (2024). [Link](https://www.tiktok.com/@artvangarde/video/7706102663498272032?is_from_webapp=1)
- Movimento de aparência orgânica, estrutura robótica e revestimento de pelo natural que introduz alguma estranheza.

Vadim Gordeev (Série de Obras Mecânicas). 
[Link](https://www.tiktok.com/@artvangarde/video/7687585362658479392) + [Instagram do artista](https://www.instagram.com/avangardeev/)
- Fragilidade robótica e material, movimento mecânico minucioso e fios assumidos como parte integrante da estrutura.

Gilbert Peyre - J'ai Froid (1998) / Haltérophile (1987-1990). ["J'ai Froid" - Filme 2007](https://www.youtube.com/watch?v=dsQbudf5pis) + ["Haltérophile"](https://www.youtube.com/watch?v=f9SxXbK72WA)
- Estrutura mecânica elaborada e movimento circular complexo e inteligente.



 
## 3. Inputs/outputs

- **Input:** - 
A câmara do computador lê o corpo do utilizador e analisa o movimento do braço direito. Como alternativa, o objeto também pode ser controlado através de um potenciómetro.

- **Output:** -
O mecanismo replica o movimento do braço direito do utilizador, ajustando-se consoante os ângulos do ombro e do cotovelo.

## 4. Esquema do circuito

![Esquema do circuito](images/Esquema_circuito.jpeg)

 
## 5. MCU + Algoritmo

### Lógica base

>**Se** detecta um corpo: rastreia o braço direito

>**Senão** não faz nada

---

### Funcionamento geral: 

#### - Python: 

- Utiliza a webcam e o MediaPipe para detetar o braço direito e calcular os ângulos do ombro e do cotovelo. Envia estes valores ao Arduino pela porta série a **115200 baud** e apresenta os ângulos no ecrã. A porta do Arduino deve ser indicada ao iniciar o programa, sendo usada por defeito a primeira câmara disponível. Para terminar, basta premir a tecla ```q```.

#### - C++ (Arduino): 

- Recebe os ângulos pela porta série no formato ```ângulo_do_ombro,ângulo_do_cotovelo```, aceitando apenas valores entre **0°** e **180°**. Quando ambos os valores são válidos, aciona os servomotores ligados aos **pinos 9 e 6**. No arranque, posiciona os dois servos em 90°. Linhas incompletas, valores inválidos ou mensagens demasiado longas são ignorados.


#### Calibração
Valores lidos: Ângulo do ombro e cotovelo entre 0° e 180°.
Limiares escolhidos: Servos posicionados em 90º.

---

### Estrutura do Código

#### - Python:

- ```calculate_angle```: Função que calcula o ângulo no ponto vertex, entre os outros dois pontos. Ajusta as coordenadas às dimensões da imagem, calcula o ângulo em graus e arredonda o resultado. Caso não seja possível efetuar o cálculo, devolve ```'None'```.

- ```main```: Lê a porta do Arduino e o índice da câmara indicados no arranque, abre a comunicação série a **115200 baud**, aguarda que o Arduino inicie e ativa a webcam. Através do MediaPipe, identifica o ombro, o cotovelo, o pulso e a anca do lado direito. Quando estes pontos estão suficientemente visíveis, calcula os ângulos do ombro e do cotovelo (ajustando este último com a operação ```"180 - ângulo"```) e envia-os ao Arduino numa linha de texto separados por vírgula. Em paralelo, exibe os pontos detetados e os respetivos ângulos sobre a imagem da câmara. Ao premir a tecla ```'q'```, encerra a câmara e fecha as janelas.

#### - C++:

- ```parseAngle```: Função que converte o texto recebido num número inteiro. Rejeita texto vazio, caracteres extra ou números fora do intervalo de **0 a 180 graus**. Se o valor for válido, guarda o ângulo na variável indicada e devolve ```true```.

- ```applyAngles```: Função que procura a vírgula que separa os valores do ombro e do cotovelo, divide a linha nesse ponto e valida ambos os valores. Se forem válidos, move os servomotores para os ângulos indicados; caso contrário, ou se faltar a vírgula, os servos mantêm-se parados.

- ```setup```: Inicia a comunicação série a **115200 baud**, associa os servos aos **pinos 9 e 6** e coloca ambos na **posição inicial de 90°**.

- ```main loop```: Lê os dados recebidos pela porta série até detetar o fim de linha (```\n```), ignorando ```\r``` para garantir compatibilidade com diferentes formatos. Quando recebe uma linha completa dentro do tamanho do buffer, processa os ângulos e prepara o buffer para a leitura seguinte.



## 6. Referências técnicas
Servo Motor Basics with Arduino. [Link](https://docs.arduino.cc/learn/electronics/servo-motors/)
- Biblioteca de programação do servo

The Cat Communication Robot. [Link](https://fabacademy.org/2025/labs/benfica/students/daniel-osika/WEEK12-13/)
- Apoio no desenvolvimento do conceito e na simplificação das dependências estruturais.

MediaPipe. [Link](https://chuoling.github.io/mediapipe/)
- Ferramenta de deteção corporal usada no rastreio do braço.
 
## 8. Registo do protótipo 

[Link para o drive](https://drive.google.com/drive/folders/1f1Ot7wqIbwGrQAwBHl8vlCQ5z8qKcim0?usp=sharing)
![Link para o drive](https://drive.google.com/drive/folders/1f1Ot7wqIbwGrQAwBHl8vlCQ5z8qKcim0?usp=sharing)


## 9. Processo

Definida a direção conceptual do projeto, o desenvolvimento avançou através de três experiências iterativas:

#### - 1.ª Experiência — Exploração inicial

Reunimos os servos, efetuámos as ligações corretas e montámos suportes provisórios com restos de esferovite e fita-cola, de forma descomprometida, para simular a articulação do ombro e do antebraço sem uma estrutura rígida. Esta fase exploratória permitiu perceber que o mecanismo precisaria de ser mais leve e vertical, apoiado numa dependência central e numa base inferior. A nível de programação, o código base que originalmente preparado para o potenciómetro, foi adaptado para responder aos dados recolhidos pela câmara do computador.

#### - 2.ª Experiência — Protótipo em MDF e impressão 3D

Com base nas conclusões anteriores, criámos um protótipo com peças de madeira cortadas em CNC (base, suportes e peças verticais) combinadas com encaixes impressos em 3D para os servos, fixados com parafusos e supercola. Como os encaixes ficaram demasiado justos, foi necessário lixá-los para inserir os motores. Durante os testes, um disco de rotação deformou-se e teve de ser substituído por uma nova peça impressa em 3D.

Surgiram também desafios de controlo e alimentação: o código foi afinado para suavizar reações demasiado bruscas e, como os fios não suportavam a carga energética necessária, o sistema passou a ser alimentado por um transformador. Além disso, o peso do MDF comprometeu a estabilidade das peças verticais.

#### - 3.ª Experiência — Reestruturação e próximos passos

Tendo em conta todos estes constrangimentos, o professor propôs uma nova estrutura pensada especificamente para reduzir o problema do peso, reaproveitando a base, os suportes e os encaixes impressos em 3D do protótipo anterior para tornar o movimento mais eficiente. 

![Esquema do circuito](images/Foto_final.jpeg)

Esta estrutura ainda não apresenta uma reação totalmente fluida devido a limitações na zona do ombro, pelo que será remodelada até ao final do semestre para responder plenamente às exigências da unidade curricular. Assim, nesta entrega, o projeto encontra-se numa fase intermédia de evolução. Nos próximos desenvolvimentos, prevê-se explorar a relação da câmara com zonas do corpo menos óbvias e mais subtis (como micromovimentos dos olhos, dedos ou expressões faciais) de modo a alcançar um resultado mais expressivo e adequado ao que o objeto pede fisicamente.



#### Modelos e peças de referência (3D)
 - Modelo completo com os motores de referência (Autodesk) [Link.](https://a360.co/4jVYkqk)
 - Peça rotativa impressa em 3D (Autodesk) [Link.](https://a360.co/4jl04cL)
 - Referência do motor MG995 (GrabCAD) [Link.](https://grabcad.com/library/servo-motor-mg-995-1)
 - Referência da estrela do servo MG995 (GrabCAD) [Link.](https://grabcad.com/library/mg995-star-horn-gear-1)



## 10. Uso de IA

O desenvolvimento do código contou com o apoio do professor André Rocha e do GitHub Copilot integrado no VS Code. Com a orientação do professor, foi elaborado um prompt para gerar o script em Python com recurso ao MediaPipe e, em seguida, o script em C++ responsável por executar as ações no Arduino. A IA foi ainda utilizada para corrigir erros e explicar o respetivo funcionamento, contribuindo para uma melhor compreensão do código.

---
> Trabalho efetuado por Maria Carrilho, nº 2024311, e Marisa Filipe, nº 2024338, em âmbito da disciplina de Design de Inovação, exercício de Computação Física final.
