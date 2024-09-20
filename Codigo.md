# Estrutura

## Maindart

- Este código define a estrutura básica de um aplicativo Flutter com várias telas. Ele utiliza o MaterialApp para gerenciar o tema e a navegação entre essas telas. Cada tela é importada de arquivos separados, o que torna o código modular e fácil de manter. A função main inicia o aplicativo chamando runApp com PacmanApp como o widget raiz:

![MainDart](https://github.com/user-attachments/assets/51e8f8f6-2fd3-405c-8a1d-489f19d92dba)

## Borderscreen

- O BorderScreen é um widget que envolve outro widget (child) dentro de um Container decorado com uma borda. A largura da borda é controlada pela propriedade borderWidth, que tem um valor padrão de 8.0. Este widget é útil quando você quer adicionar uma borda ao redor de um widget específico, mantendo o código modular e reutilizável.

![BorderScreen](https://github.com/user-attachments/assets/1e0086fb-0b90-4d66-8ab1-911c06d74990)<br>

## CustomButton

- O CustomButton é um widget que cria um botão personalizado com texto e uma borda de cor específica. Ele utiliza GestureDetector para detectar toques e executar a função onPressed quando o botão é pressionado. O botão é estilizado usando um Container com borda e preenchimento, e o texto é centralizado dentro do botão. Este widget é útil para criar botões estilizados e reutilizáveis em uma aplicação Flutter.

![CustomButton1](https://github.com/user-attachments/assets/c4797493-4b4e-4442-b8d9-06effbffe82c)<br>
![CustomButton2](https://github.com/user-attachments/assets/94e1131c-5413-4e98-8d2c-40f02b0a1bb2)<br>

## Tela inicial

- O InitialScreen é um widget que define a tela inicial de um jogo Pac-Man. Ele usa BorderScreen para adicionar uma borda ao redor do conteúdo da tela. A tela exibe o título "Pac-man", uma imagem, e um texto "Play" que, quando pressionado, navega para a tela do menu. A interface é estilizada com fontes e cores específicas para se parecer com a temática do Pac-Man.

![EstrategiasScreen1](https://github.com/user-attachments/assets/6ab7c258-b323-4ccf-b8e6-1170516ecbf4)<br>
![EstrategiasScreen2](https://github.com/user-attachments/assets/7ae4d5e5-392f-4384-93ef-e5710a480146)<br>
![EstrategiasScreen3](https://github.com/user-attachments/assets/153e576c-cea8-480d-b8e9-77e13a4eee4c)<br>

## Menu

- O MenuScreen é um widget que define uma tela de menu com botões para navegar para diferentes seções do aplicativo e um formulário de login no topo direito da tela. O uso de BorderScreen adiciona uma borda ao redor do conteúdo, CustomButton cria botões estilizados, e Stack permite a sobreposição de widgets, posicionando o formulário de login sobre o conteúdo centralizado.

![MenuScreen1](https://github.com/user-attachments/assets/79dc5365-1bb1-4147-988b-9195dd585996)<br>
![MenuScreen2](https://github.com/user-attachments/assets/4ad5dbe1-0bf6-4163-b62c-a157527d920c)<br>
![MenuScreen3](https://github.com/user-attachments/assets/1f5cb578-deb6-400c-845b-72cc73d0c328)<br>
![MenuScreen4](https://github.com/user-attachments/assets/9fb50c67-5577-4ef3-ac3c-1d6a73a354bd)<br>

## Personagens

- Este código cria uma tela que exibe informações sobre personagens do Pac-man. Utiliza BorderScreen para adicionar uma borda ao redor da tela, Scaffold para estruturar a tela, e CharacterSection para formatar cada personagem individualmente. As imagens e descrições dos personagens são exibidas usando uma combinação de widgets Column e Row.

![CharacterScreen1](https://github.com/user-attachments/assets/8e1e9ddb-d797-483b-8ca3-23238b38abe8)<br>
![CharacterScreen2](https://github.com/user-attachments/assets/1007dab1-0761-416f-b707-8ead7bca715d)<br>
![CharacterScreen3](https://github.com/user-attachments/assets/24140b32-a719-41fa-8800-e9544cdbcc7a)<br>

## Frutas

- Este código cria uma tela que exibe informações sobre frutas relacionadas ao jogo Pac-man. Utiliza BorderScreen para adicionar uma borda ao redor da tela, Scaffold para estruturar a tela, e uma combinação de Row e Column widgets para organizar a exibição de cada fruta com sua imagem e nome. As imagens são carregadas a partir de URLs e são acompanhadas por textos estilizados.

![FruitsScreen1](https://github.com/user-attachments/assets/ee2faeeb-b902-4baf-a45d-5d0d778a7528)<br>
![FruitsScreen2](https://github.com/user-attachments/assets/2514c928-ed0c-4702-907e-6ff3d8c65859)<br>
![FruitsScreen3](https://github.com/user-attachments/assets/635ea8d9-96f6-48ec-811f-72eb74b4c1af)<br>
![FruitsScreen4](https://github.com/user-attachments/assets/9df9ebe8-dd04-46b3-8cfa-c5105cca0ef0)<br>

## Historia

- Este código cria uma tela que exibe informações sobre a história do jogo Pac-man. Utiliza BorderScreen para adicionar uma borda ao redor da tela, Scaffold para estruturar a tela, e uma combinação de Container, Text e StorySection widgets para organizar e exibir o conteúdo da história com estilos específicos. As seções da história são exibidas em containers com bordas arredondadas e texto centralizado, seguindo um estilo visual consistente.

![StoryScreen1](https://github.com/user-attachments/assets/6ec96699-2115-4630-a56f-85b73aec3392)<br>
![StoryScreen2](https://github.com/user-attachments/assets/a7212b26-6d6a-4cdb-a351-1a88a987bd89)<br>
![StoryScreen3](https://github.com/user-attachments/assets/1bf9b7e3-b903-4cc3-8dc8-7b16e099230c)<br>

## Estratégias

- Nessa código, define uma tela chamada StrategiesScreen, que exibe estratégias de jogo em uma interface estilizada. A tela tem um fundo preto, um título "Estratégias" no topo em uma AppBar roxa, e uma lista de textos explicativos, cada um com bordas roxas e estilizados em uma fonte retro. A estrutura é composta por um Scaffold contendo um SingleChildScrollView com uma coluna centralizada que exibe o título e as estratégias.

![EstrategiasScreen1](https://github.com/user-attachments/assets/c01987c7-1a1b-48c7-a6a2-ba2c1aa9b143)<br>
![EstrategiasScreen2](https://github.com/user-attachments/assets/cd51cb3d-e53b-47a7-8759-8874ec3e7292)<br>
![EstrategiasScreen3](https://github.com/user-attachments/assets/a0d979a4-f4a8-4bcd-bef0-bb0dcfe082a2)<br>

# Resultado

![Captura de Tela (181)](https://github.com/user-attachments/assets/35a1c6bc-2c80-45f9-8244-caf28f112283)<br>
![Menu (2)](https://github.com/user-attachments/assets/c08ccaa9-0eb1-4364-b21e-9b1eea064de4)<br>
![app3](https://github.com/user-attachments/assets/fdd562c6-9964-4c63-940f-c3ab80f5e674)<br>
![app5](https://github.com/user-attachments/assets/5ddd26be-5de4-4ef3-acee-084788f46b33)<br>
![app4](https://github.com/user-attachments/assets/26b16f06-ef46-4250-bcbd-27fd34f07b4c)<br>
![Estrategias](https://github.com/user-attachments/assets/7b063b75-3dfa-4a5f-b11d-6664313af9f5)<br>

## Diagrama

![Diagrama](https://github.com/user-attachments/assets/b7846b04-8de9-41da-b0db-97b1f05fd51d)

## Link do Vídeo

- Link do vídeo do App funcionando.

- https://youtube.com/shorts/5dLLhe3_KPY?feature=share