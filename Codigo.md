# Estrutura

## Maindart

- Este código define a estrutura básica de um aplicativo Flutter com várias telas. Ele utiliza o MaterialApp para gerenciar o tema e a navegação entre essas telas. Cada tela é importada de arquivos separados, o que torna o código modular e fácil de manter. A função main inicia o aplicativo chamando runApp com PacmanApp como o widget raiz.

![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/maindart.png)<br>

## Borderscreen

- O BorderScreen é um widget que envolve outro widget (child) dentro de um Container decorado com uma borda. A largura da borda é controlada pela propriedade borderWidth, que tem um valor padrão de 8.0. Este widget é útil quando você quer adicionar uma borda ao redor de um widget específico, mantendo o código modular e reutilizável.

![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/border.png)<br>

## CustomButton

- O CustomButton é um widget que cria um botão personalizado com texto e uma borda de cor específica. Ele utiliza GestureDetector para detectar toques e executar a função onPressed quando o botão é pressionado. O botão é estilizado usando um Container com borda e preenchimento, e o texto é centralizado dentro do botão. Este widget é útil para criar botões estilizados e reutilizáveis em uma aplicação Flutter.

![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/button1.png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/button2.png)<br>

## Tela inicial

- O InitialScreen é um widget que define a tela inicial de um jogo Pac-Man. Ele usa BorderScreen para adicionar uma borda ao redor do conteúdo da tela. A tela exibe o título "Pac-man", uma imagem, e um texto "Play" que, quando pressionado, navega para a tela do menu. A interface é estilizada com fontes e cores específicas para se parecer com a temática do Pac-Man.

![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/initial1.png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/initial2.png)<br>

## Menu

- O MenuScreen é um widget que define uma tela de menu com botões para navegar para diferentes seções do aplicativo e um formulário de login no topo direito da tela. O uso de BorderScreen adiciona uma borda ao redor do conteúdo, CustomButton cria botões estilizados, e Stack permite a sobreposição de widgets, posicionando o formulário de login sobre o conteúdo centralizado.

![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/menu1.png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/menu2.png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/menu3.png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/menu4.png)<br>

## Personagens

- Este código cria uma tela que exibe informações sobre personagens do Pac-man. Utiliza BorderScreen para adicionar uma borda ao redor da tela, Scaffold para estruturar a tela, e CharacterSection para formatar cada personagem individualmente. As imagens e descrições dos personagens são exibidas usando uma combinação de widgets Column e Row.

![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/personagem1.png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/personagem2.png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/personagem3.png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/personagem4.png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/personagem5.png)<br>

## Frutas

- Este código cria uma tela que exibe informações sobre frutas relacionadas ao jogo Pac-man. Utiliza BorderScreen para adicionar uma borda ao redor da tela, Scaffold para estruturar a tela, e uma combinação de Row e Column widgets para organizar a exibição de cada fruta com sua imagem e nome. As imagens são carregadas a partir de URLs e são acompanhadas por textos estilizados.

![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/fruta1.png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/fruta2.png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/fruta3.png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/fruta4.png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/fruta5.png)<br>

## Historia

- Este código cria uma tela que exibe informações sobre a história do jogo Pac-man. Utiliza BorderScreen para adicionar uma borda ao redor da tela, Scaffold para estruturar a tela, e uma combinação de Container, Text e StorySection widgets para organizar e exibir o conteúdo da história com estilos específicos. As seções da história são exibidas em containers com bordas arredondadas e texto centralizado, seguindo um estilo visual consistente.

![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/historia1.png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/historia2.png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/historia3.png)<br>

# Resultado

![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/Captura%20de%20Tela%20(181).png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/Captura%20de%20Tela%20(182).png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/app3.png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/app4.png)<br>
![](https://github.com/Amanda-Meneghin/ATV-Mobile-Pac-mam/blob/main/app5.png)<br>

## Diagrama