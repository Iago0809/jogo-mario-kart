<h1>Desafio de projeto do Felipão: Brasilia Kart.JS</h1>

  <table>
        <tr>
            <td>
                <img src="./docs/header.gif" alt="Mario Kart" width="200">
            </td>
            <td>
                <b>Objetivo:</b>
                <p>Presidentes Kart é uma série de jogos de corrida desenvolvida e publicada pela Nintendo. Nosso desafio será criar uma lógica de um jogo de vídeo game para simular corridas de Mario Kart, levando em consideração as regras e mecânicas abaixo.</p>
            </td>
        </tr>
    </table>

<h2>Players</h2>
<table style="border-collapse: collapse; width: 800px; margin: 0 auto;">
  <tr>
      <td style="border: 1px solid black; text-align: center;">
          <p>Bolsonaro</p>
          <img src="./docs/mario.gif" alt="Mario Kart" width="60" height="60">
      </td>
      <td style="border: 1px solid black; text-align: center;">
          <p>Velocidade: 17</p>
          <p>Manobrabilidade: 18</p>
          <p>Poder: 22</p>
          <p>Pontos: 4</p>
      </td>

      <td style="border: 1px solid black; text-align: center;">
          <p>Lula</p>
          <img src="./docs/peach.gif" alt="Mario Kart" width="60" height="60">
      </td>
      <td style="border: 1px solid black; text-align: center;">
          <p>Velocidade: 16</p>
          <p>Manobrabilidade: 9</p>
          <p>Poder: 13</p>
          <p>Pontos: 3</p>
      </td>

      <td style="border: 1px solid black; text-align: center;">
          <p>Nicolas Ferreira</p>
          <img src="./docs/yoshi.gif" alt="Mario Kart" width="60" height="60">
      </td>
      <td style="border: 1px solid black; text-align: center;">
          <p>Velocidade: 18</p>
          <p>Manobrabilidade: 20</p>
          <p>Poder: 17</p>
          <p>Pontos: 3</p>
      </td>
  </tr>

  <tr>
      <td style="border: 1px solid black; text-align: center;">
          <p>Alexandre de Moraes</p>
          <img src="./docs/bowser.gif" alt="Mario Kart" width="60" height="60">
      </td>
      <td style="border: 1px solid black; text-align: center;">
          <p>Velocidade: 12</p>
          <p>Manobrabilidade: 19</p>
          <p>Poder: 13</p>
          <p>Pontos: 5</p>
      </td>

      <td style="border: 1px solid black; text-align: center;">
          <p>-</p>
          <img src="./docs/luigi.gif" alt="Mario Kart" width="60" height="60">
      </td>
      <td style="border: 1px solid black; text-align: center;">
          <p>Velocidade: -</p>
          <p>Manobrabilidade: -</p>
          <p>Poder: -</p>
          <p>Pontos: -</p>
      </td>

      <td style="border: 1px solid black; text-align: center;">
          <p>-</p>
          <img src="./docs/dk.gif" alt="Mario Kart" width="60" height="60">
      </td>
      <td style="border: 1px solid black; text-align: center;">
          <p>Velocidade: -</p>
          <p>Manobrabilidade: -</p>
          <p>Poder: -</p>
          <p>Pontos: -</p>
      </td>
  </tr>
</table>
<p></p>

<h3>🕹️ Regras & mecânicas:</h3>

<b>Jogadores:</b>

<input type="checkbox" id="jogadores-item" />
<label for="jogadores-item">O Computador deve receber dois personagens para disputar a corrida em um objeto cada</label>

<b>Pistas:</b>

<ul>
  <li><input type="checkbox" id="pistas-1-item" /> <label for="pistas-1-item">Os personagens irão correr em uma pista aleatória de 5 rodadas</label></li>
  <li><input type="checkbox" id="pistas-2-item" /> <label for="pistas-2-item">A cada rodada, será sorteado um bloco da pista que pode ser uma reta, curva ou confronto</label>
    <ul>
      <li><input type="checkbox" id="pistas-2-1-item" /> <label for="pistas-2-1-item">Caso o bloco da pista seja uma RETA, o jogador deve jogar um dado de 6 lados e somar o atributo VELOCIDADE, quem vencer ganha um ponto</label></li>
      <li><input type="checkbox" id="pistas-2-2-item" /> <label for="pistas-2-2-item">Caso o bloco da pista seja uma CURVA, o jogador deve jogar um dado de 6 lados e somar o atributo MANOBRABILIDADE, quem vencer ganha um ponto</label></li>
      <li><input type="checkbox" id="pistas-2-3-item" /> <label for="pistas-2-3-item">Caso o bloco da pista seja um CONFRONTO, o jogador deve jogar um dado de 6 lados e somar o atributo PODER, quem perder, perde um ponto</label></li>
      <li><input type="checkbox" id="pistas-2-3-item" /> <label for="pistas-2-3-item">Nenhum jogador pode ter pontuação negativa (valores abaixo de 0)</label></li>
    </ul>
  </li>
</ul>

<b>Condição de vitória:</b>

<input type="checkbox" id="vitoria-item" />
<label for="vitoria-item">Ao final, vence quem acumulou mais pontos</label>