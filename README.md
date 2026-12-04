# 🔧 Fresa CNC

Montagem de uma fresa CNC para fabricar as peças estruturais do [Robô Agrícola Terrestre](https://github.com/[SEU-USUARIO]/robo-agricola-terrestre).

**Status:** 🚧 Em andamento
**Contexto:** Projeto de extensão, Ciência da Computação, UFMT

## 🎯 Objetivo
Um dos desafios de montar um robô agrícola do zero foi o custo de fabricação e de mão de obra para produzir os componentes metálicos do robô. Isso reduz o orçamento para comprar os equipamentos que serão acoplados, como por exemplo: câmeras, LEDs UV, etc.
Para resolver este problema, estamos montando uma fresa CNC do zero para fabricar os componentes estruturais. Com esta fresa pronta, o custo de fabricação do robô agrícola e de outros projetos futuros será bem menor.
## 📅 Linha do tempo
- **Fase 1 – Início da montagem** 
   Recebemos esta Fresa CNC parcialmente montada

  ![Início da montagem da fresa CNC](docs/imagens/FresaCNCinicio.jpeg)
  ![Estrutura da fresa CNC, outra vista](docs/imagens/FresaCNCinicio2.jpeg)

- **Fase 2 – Montagem dos Componentes**
- Seguimos na montagem da fresa CNC: já instalamos o Arduino para controlar os eixos X, Y e Z, montamos a parte mecânica do eixo Y, recebemos o motor da fresa   (spindle) e já colocamos o eixo Y em movimento nos primeiros testes
 ![Instalação do Arduino para os eixos X, Y e Z](docs/imagens/ArduinoControllerFresaCNC.jpeg)
  ![Instalação do motor do eixo Y](docs/imagens/MotorEixoYFResaCNC.jpeg)
  ![Motor da fresa / spindle](docs/imagens/MotorEixoZparaAfresa.jpeg)
  [Ver vídeo do eixo Y em movimento](docs/imagens/FresaCNCeixoYcomeçandoAviver.mp4)
- **Fase 3 – Calibração e primeiros cortes**
- Pausado por conta das ferias de final de ano.
- Mas assim que voltar, os testes inciais serão na madeira e depois em peça metálica.

## 🧰 Tecnologias
- Firmware / controle: C
- Scripts de apoio (G-code, calibração): Python

## 📁 Estrutura
- `docs/imagens/`: fotos e vídeos da montagem
- `firmware/`: código do controlador
- `cad/`: desenhos e modelos 3D
- `pecas-fabricadas/`: peças já produzidas pela fresa

## ✅ Próximos passos
- [ ] Concluir montagem mecânica
- [ ] Ligar e configurar eletrônica e drivers
- [ ] Calibrar eixos
- [ ] Fabricar a primeira peça do robô agrícola
