<hr>
<h2 id="triggers">⚙️ Gatilhos</h2>
<p>Os gatilhos determinam quando uma doença será contraída. Cada gatilho pode conter grupos de <a href="https://github.com/RaulH22/LyriusDesies/wiki/conditions/">conditions</a> diferentes.</p>
<p>Cada gatilho tem parâmetros específicos e algumas condições específicas, cheque abaixo.</p>
<p>Uma doença pode ter mais de um gatilho.</p>

<!--StartFragment--><hr data-start="95" data-end="98" class="">
<h2 id="sintaxe">📌 Sintaxe Geral</h2>
<p>Padrão da condição:</p>
<pre><code>triggers:
    &lt;GATILHO&gt;:
      enabled: &lt;true/false&gt;
      chance: &lt;0-100&gt;
      conditions: &lt;LISTA DE CONDICOES&gt;
</code></pre>

<p>Para checar as <a href="https://github.com/RaulH22/LyriusDesies/wiki/conditions/">conditions</a> veja a pagina correspondente.</p>

<!--StartFragment--><hr data-start="95" data-end="98" class="">
<h2 id="condition_types">⚡ Tipos de condições</h2>

<details>
<summary><h3 id="time_tick">🕐 TIME_TICK</h3></summary>
<p>⚠️ É necessario ter a condição de tipo TIME</p>
<p>⚠️ Chance deve ser sempre 100 para que não fique resetando o tempo</p>
<p><b>Descrição:</b> Verifica o jogador a cada periodo de tempo.</p>
<p><b>Descrição:</b> Se ele cumprir as condições por esse periodo ele é contaminado!</p>
<h4>📚 Exemplo</h4>
    <pre><code>triggers:
    TIME_TICK:
      enabled: true
      conditions:
        base:
          tempo_exposto:
            type: TIME
            value: "10;atWater=true;biome=SNOWY_PLAINS"</code></pre>
  </li>
</ul>
</details>

<details>
<summary><h3 id="time_tick">🦠 CONTAGION</h3></summary>
<p>Condições sao opcionais! Lembre-se que para ativar o gatilho CONTAGION os meios de <a href="https://github.com/RaulH22/LyriusDesies/wiki/contagion">contaminação</a> da doença devem estar configurado.</p>
<p><b>Descrição:</b> Ativa quando o player tenta ser contaminado!</p>
<h4>📚 Exemplo</h4>
    <pre><code>triggers:
    CONTAGION:
      enabled: true
      conditions:
        group1:
          tempo_exposto:
            type: TIME
            chance: 10
            value: "10;atWater=true;biome=SNOWY_PLAINS"</code></pre>
  </li>
</ul>
</details>


<details>
<summary><h3 id="time_tick">🗡️ ENTITY_DAMAGE</h3></summary>
<p>⚠️ É necessario ter a condição de tipo DAMAGE</p>
<p>Condições sao opcionais! </p>
<p><b>Descrição:</b> Ativa quando o player recebe dano!</p>
<h4>📚 Exemplo</h4>
    <pre><code>  triggers:
    ENTITY_DAMAGE:
      enabled: true
      conditions:
        group1:
          condition1:
            type: DAMAGE
            value: cause=FALL;damage>=8</code></pre>
  </li>
</ul>
</details>