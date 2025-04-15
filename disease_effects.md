<hr>
<h1 id="effects">💀 Effeitos</h1>
<p>Os efeitos são o que a doença faz com o jogador.</p>
<p>Cada efeitos tem parâmetros específicos, cheque abaixo.</p>
<p>Uma doença pode ter mais de um efeito.</p>

<!--StartFragment--><hr data-start="95" data-end="98" class="">
<h2 id="sintaxe">📌 Sintaxe Geral</h2>
<p>Padrão do efeito:</p>
<pre><code>effects:
    &lt;ID_DO_EFEITO&gt;:
      type: &lt;EFFECT_TYPE&gt;
      value: &lt;PARAMETROS&gt;
      chance: &lt;0-100&gt;
      time: &lt;SEGUNDOS&gt;
      conditions: &lt;GRUPOS DE CONDICOES&gt;
</code></pre>

<!--StartFragment--><hr data-start="95" data-end="98" class="">
<h2 id="condition_types">🔫 Tipos de gatilhos</h2>

<details>
<summary><h3 id="potion_effect">🧪 POTION_EFFECT</h3></summary>
<p><b>Descrição:</b> Da effeito de poção ao jogador para um jogador sempre que ele tiver com a doença!</p>
<p><b>Parametros:</b> <code>&lt;PotionEffect&gt; &lt;TEMPO&gt; &lt;LEVEL&gt; &lt;boolean_particles&gt; &lt;boolean_icon&gt;</code><p>
<h4>📚 Exemplo</h4>
<pre><code>effects:
    lentidao:
      type: POTION_EFFECT
      value: SLOW 120 1 true true</code></pre>
  </li>
</ul>
</details>

<details>
<summary><h3 id="potion_effect">🔊 SOUND</h3></summary>
<p><b>Descrição:</b> Faz tocar algum <a href="https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html">som</a> especifico no local do jogador!</p>
<p><b>Parametros:</b> <code>&lt;SOM&gt; &lt;VOLUME&gt;</code><p>
<h4>📚 Exemplo</h4>
<pre><code>effects:
    copper_sound:
      type: SOUND
      chance: 100 
      time: 1 
      value: "BLOCK_COPPER_STEP 0.5"
      conditions:
        group1:
          condition:
            type: PLAYER
            value: "atwater=true"
        group2:
          condition:
            type: PLAYER
            value: "ismoving=true"
  </li>
</ul>
</details>

<details>
<summary><h3 id="attribute">🏷️ ATTRIBUTE</h3></summary>
<p><b>Descrição:</b> Altera algum atributo do jogador!</p>
<p><b>Parametros:</b> <code>&lt;AttributeType&gt; &lt;number&gt; &lt;AttributeOperation&gt;</code><p>
<h4>📚 Exemplo</h4>
<pre><code>effects:
    speed_debuff:
      type: ATTRIBUTE
      value: GENERIC_MOVEMENT_SPEED -0.5 MULTIPLY_SCALAR_1</code></pre>
  </li>
</ul>
</details>

<details>
<summary><h3 id="damage">🗡️ DAMAGE</h3></summary>
<p><b>Descrição:</b> Da dano ao jogador a cada certo perio de tempo!</p>
<p><b>Parametros:</b> <code>time=&lt;TICKS&gt;</code> ; <code>damage=&lt;double_value&gt;</code> ; <code>cause=&lt;DamageCause&gt;</code><p> 
<h4>📚 Exemplo</h4>
<pre><code>effects:
    bleed_damage:
      type: DAMAGE
      time: 3
      value: "damage=1.0; cause=CUSTOM"</code></pre>
  </li>
</ul>
</details>

<details>
<summary><h3 id="command">🧾 COMMAND</h3></summary>
<p><b>Descrição:</b> Executa comandos a cada certo período de tempo. Comandos podem ser executados pelo console (<code>c:</code>) ou pelo próprio jogador (<code>p:</code>).</p>
<p><b>Parâmetros:</b></p>
<ul>
  <li><code>time=&lt;TICKS&gt;</code>: Intervalo entre execuções.</li>
  <li><code>chance=&lt;0-100&gt;</code>: Chance de execução por ciclo.</li>
  <li><code>c:&lt;comando&gt;</code>: Executa o comando pelo console.</li>
  <li><code>p:&lt;comando&gt;</code>: Executa o comando pelo jogador.</li>
</ul>
<h4>📚 Exemplo</h4>
<pre><code>effects:
    curse_commands:
      type: COMMAND
      time: 5
      value: "c:effect give %player% minecraft:blindness 5; p:say estou amaldiçoado"</code></pre>
</details>

<details>
<summary><h3 id="particle">✨ PARTICLE</h3></summary>
<p><b>Descrição:</b> Gera partículas simples no jogador de forma contínua.</p>
<p><b>Parâmetros:</b></p>
<ul>
  <li><code>particle=&lt;ParticleType&gt;</code>: Tipo da partícula (ex: FLAME, SMOKE, etc).</li>
  <li><code>amount=&lt;int&gt;</code>: Quantidade de partículas.</li>
  <li><code>x=&lt;double&gt;</code>, <code>y=&lt;double&gt;</code>, <code>z=&lt;double&gt;</code>: Offsets da posição.</li>
  <li><code>life=&lt;ticks&gt;</code>: Tempo de vida da particula.</li>
  <li><code>time=&lt;ticks&gt;</code>: Intervalo entre execuções.</li>
  <li><code>pivot=&lt;FEET|BODY|HEAD&gt;</code>: Ponto de origem das partículas.</li>
</ul>
<h4>📚 Exemplo</h4>
<pre><code>effects:
    smoke_aura:
      type: PARTICLE
      value: "particle=SMOKE_NORMAL; amount=5; x=0.2; y=1; z=0.2; time=10; life=100; pivot=BODY"</code></pre>
</details>

<details>
<summary><h3 id="colored_particle">🌈 COLORED_PARTICLE</h3></summary>
<p><b>Descrição:</b> Gera partículas coloridas com uma cor RGB definida, ideal para efeitos visuais personalizados.</p>
<p><b>Parâmetros:</b></p>
<ul>
  <li><code>particle=&lt;ParticleType&gt;</code>: Tipo da partícula (deve aceitar cor, como REDSTONE).</li>
  <li><code>color=#RRGGBB</code>: Cor da partícula em hexadecimal (ex: <code>#ff0008</code>).</li>
  <li><code>amount=&lt;int&gt;</code>, <code>x=&lt;double&gt;</code>, <code>y=&lt;double&gt;</code>, <code>z=&lt;double&gt;</code></li>
  <li><code>life=&lt;ticks&gt;</code>, <code>time=&lt;ticks&gt;</code>, <code>pivot=&lt;FEET|BODY|HEAD&gt;</code></li>
</ul>
<h4>📚 Exemplo</h4>
<pre><code>effects:
    blood_aura:
      type: COLORED_PARTICLE
      time: 1
      value: "particle=REDSTONE; color=#ff0008; amount=10; x=0.2; y=1; z=0.2; time=10; life=100; pivot=HEAD"</code></pre>
</details>

<details>
<summary><h3 id="block_break_particle">🧱 BLOCK_BREAK_PARTICLE</h3></summary>
<p><b>Descrição:</b> Gera partículas de quebra de bloco ao redor do jogador com base em um tipo de material.</p>
<p><b>Parâmetros:</b></p>
<ul>
  <li><code>particle=BLOCK</code>: Sempre use <code>BLOCK</code> ou equivalente suportado.</li>
  <li><code>material=&lt;Material&gt;</code>: Material do bloco a ser simulado (ex: STONE, DIRT).</li>
  <li><code>amount=&lt;int&gt;</code>, <code>x=&lt;double&gt;</code>, <code>y=&lt;double&gt;</code>, <code>z=&lt;double&gt;</code></li>
  <li><code>life=&lt;ticks&gt;</code>, <code>time=&lt;ticks&gt;</code>, <code>pivot=&lt;FEET|BODY|HEAD&gt;</code></li>
</ul>
<h4>📚 Exemplo</h4>
<pre><code>effects:
    crumble_effect:
      type: BLOCK_BREAK_PARTICLE
      time: 1
      value: "particle=BLOCK; material=GRAVEL; amount=15; x=0.5; y=1; z=0.5; time=15; life=80; pivot=FEET"</code></pre>
</details>

<details>
<summary><h3 id="item_break_particle">🎁 ITEM_BREAK_PARTICLE</h3></summary>
<p><b>Descrição:</b> Gera partículas de quebra de item, simulando o estouro de um item específico ao redor do jogador.</p>
<p><b>Parâmetros:</b></p>
<ul>
  <li><code>particle=ITEM</code>: Sempre use <code>ITEM</code> ou similar compatível.</li>
  <li><code>material=&lt;Material&gt;</code>: Material do item a ser simulado (ex: APPLE, BONE).</li>
  <li><code>amount=&lt;int&gt;</code>, <code>x=&lt;double&gt;</code>, <code>y=&lt;double&gt;</code>, <code>z=&lt;double&gt;</code></li>
  <li><code>life=&lt;ticks&gt;</code>, <code>time=&lt;ticks&gt;</code>, <code>pivot=&lt;FEET|BODY|HEAD&gt;</code></li>
</ul>
<h4>📚 Exemplo</h4>
<pre><code>effects:
    bone_fragments:
      type: ITEM_BREAK_PARTICLE
      time: 1
      value: "particle=ITEM; material=BONE; amount=8; x=0.3; y=1; z=0.3; time=10; life=60; pivot=BODY"</code></pre>
</details>