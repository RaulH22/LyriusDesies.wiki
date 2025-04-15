<hr class="">

<h1 id="condicoes">🧪 Condições</h1>
<p>Condições são verificações usadas para definir gatilhos, imunidades e curas em doenças. Elas verificam o estado do jogador e retornam verdadeiro ou falso.</p>
<p>Você pode combiná-las com sintaxe lógica poderosa.</p>

<hr class="">

<h2 id="sintaxe">🧠 Lógica</h2>
<p>
  As condições são agrupadas por nomes, onde cada grupo representa uma lógica <strong>AND</strong> entre os parâmetros internos. Os grupos são então avaliados com lógica <strong>OR</strong> entre si. Ou seja:
</p>
<pre><code>condicao1:
  type: &lt;tipo da condicao&gt;
  value: &lt;parametros&gt;</code></pre>

<p>Várias condições podem ser organizadas na estrutura <code>conditions</code> funcionando como (E) e (OU).</p>
<pre><code>conditions:
  grupo1: # Todas as condições aqui devem ser verdadeiras (AND)
    condicao1:
      type: DAMAGE
      value: cause=ENTITY_ATTACK; damage>=4
    condicao2:
      type: PERMISSION
      value: "!lyriusdisease.immune.low_fall"
  grupo2: # Se qualquer grupo inteiro for verdadeiro, a condição geral é satisfeita (OR entre grupos)
    condicao1:
      type: DAMAGE
      value: cause=ENTITY_ATTACK; damage>=10</code></pre>

<hr class="">

<h2 id="tipos-condicao">🎯 Tipos de Condição</h2>
<p><strong>Parâmetros múltiplos são separados por ponto e vírgula (<code>;</code>).</strong></p>
<p><strong>Os parâmetros usam <a href="https://github.com/RaulH22/LyriusDesies/wiki/operators">operadores</a> customizados dependendo do que estiver verificando. Cheque a página específica para mais.</strong></p>

<details open>
  <summary><h3 id="permission">🪪 PERMISSION</h3></summary>
  <p><b>Descrição:</b> Verifica se o jogador possui a permissão do <code>value</code>.</p>
  <p><b>Parâmetros:</b> <code>!</code> opcional no começo do <code>value</code> para inverter.</p>
  <pre><code>permission_condition:
  type: PERMISSION
  value: "lyriusdisease.immune.all"</code></pre>
</details>

<details>
  <summary><h3 id="player">🧝 PLAYER</h3></summary>
  <p><b>Descrição:</b> Verifica se o jogador possui os <b>parâmetros</b> especificados no momento. Os parâmetros disponíveis são divididos em quatro tipos:</p>

  <ul>
    <li><b>📏 Numéricos:</b> Comparações com números, como maior, menor ou igual.</li>
    <li><b>🔤 Strings:</b> Correspondência exata ou via regex com valores de texto.</li>
    <li><b>🔘 Booleanos:</b> Verificações de verdadeiro/falso.</li>
    <li><b>🛠️ Customizados:</b> Verificações específicas como itens, equipamentos e scoreboard.</li>
  </ul>

  <hr>

  <h4>📏 Parâmetros Numéricos</h4>
  <ul>
    <li><b>fireticks</b>: Tempo em ticks que o jogador está pegando fogo.<br><code>value: fireticks>20</code></li>
    <li><b>freezeticks</b>: Tempo que o jogador está congelado.<br><code>value: freezeticks>=10</code></li>
    <li><b>height</b>: Altura Y do jogador.<br><code>value: height>=70</code></li>
    <li><b>food</b>: Nível de fome do jogador (0–20).<br><code>value: food<=6</code></li>
    <li><b>level</b>: Nível de experiência do jogador.<br><code>value: level>=30</code></li>
    <li><b>sleepticks</b>: Tempo que o jogador está dormindo.<br><code>value: sleepticks>60</code></li>
    <li><b>light</b>: Nível de luz no local onde o jogador está (0–15).<br><code>value: light<5</code></li>
    <li><b>arrowsinbody</b>: Número de flechas presas no jogador.<br><code>value: arrowsinbody>=3</code></li>
  </ul>

  <h4>🔤 Parâmetros String</h4>
  <ul>
    <li><b>world</b>: Nome do mundo.<br><code>value: world=world</code></li>
    <li><b>biome</b>: Bioma atual do jogador.<br><code>value: biome=in(SNOWY_PLAINS,TAIGA)</code></li>
    <li><b>weather</b>: Clima atual. Pode ser <code>clear</code>, <code>rain</code> ou <code>storm</code>.<br><code>value: weather=rain</code></li>
    <li><b>haspotioneffect</b>: Nome do efeito de poção ativo. Suporta regex.<br><code>value: haspotioneffect~.*speed.*</code></li>
  </ul>

  <h4>🔘 Parâmetros Booleanos</h4>
  <ul>
    <li><b>atwater</b>: Verifica se o jogador está em contato com água.<br><code>value: atwater=true</code></li>
  </ul>

  <h4>🛠️ Parâmetros Customizados</h4>
  <ul>
    <li><b>equipment</b>: Verifica se o jogador está vestindo determinado item (por material).<br><code>value: equipment=DIAMOND_CHESTPLATE</code></li>
    <li><b>hasitem</b>: Verifica se o jogador possui um item específico, com NBT opcional.<br><code>value: hasitem=DIAMOND{display:{Name:'"§bEspada Suprema"'}};</code></li>
    <li><b>hasitemcategory</b>: Verifica se o jogador possui um item listado numa categoria definida em <code>config.yml</code>.<br><code>value: hasitemcategory=swords</code></li>
    <li><b>scoreboard</b>: Verifica o valor de um objetivo no scoreboard.<br><code>value: scoreboard=kills:>=10</code></li>
  </ul>

  <h4>📚 Exemplo completo</h4>
  <pre><code>player_cond:
  type: PLAYER
  value: "fireticks>20;freezeticks>=10;height>=70;atwater=true;world=world;biome=in(SNOWY_PLAINS,TAIGA);weather=rain;haspotioneffect~.*speed.*;arrowsinbody>=3;equipment=DIAMOND_CHESTPLATE;food<=6;level>=30;sleepticks>60;scoreboard=kills:>=10;light<5;hasitem=DIAMOND{display:{Name:'\"§bEspada Suprema\"'}};hasitemcategory=swords"</code></pre>
</details>

<details>
  <summary><h3 id="disease">🦠 DISEASE</h3></summary>
  <p><b>Descrição:</b> Verifica se o jogador uma doença com <b>parâmetros</b> especificados no momento. Parametros:</p>

  <h4>🔤 Parâmetros String</h4>
  <ul>
    <li><b>disease</b>: Id da doença.<br><code>value: disease=pneumonia</code></li>
    <li><b>group</b>: Grupo da doença.<br><code>value: group=lung</code></li>
  </ul>

  <h4>📏 Parâmetros Numéricos</h4>
  <ul>
    <li><b>time</b>: Tempo em que o jogador esta com a doença, aceita-se sulfixos de tempo como <code>s</code>, para segundos,<code>m</code>, para minutos, <code>h</code>, para horas e <code>d</code>, para dias.<br><code>value: time>20s</code></li>
  </ul>

  <h4>📚 Exemplo completo</h4>
  <pre><code>disease_condition:
  type: DISEASE
  value: "disease=pneumonia; group=lung; time>20s"</code></pre>
</details>

<details>
  <summary><h3 id="placeholder">🏷️ PLACEHOLDER</h3></summary>
  <p><b>Descrição:</b> Compara placeholders do PlaceholderAPI no momento especifico.</p>
  <p><strong>Os parâmetros usam <a href="https://github.com/RaulH22/LyriusDesies/wiki/operators">operadores</a> customizados dependendo do que estiver verificando. Cheque a página específica para mais.</strong></p>

  <h4>📚 Exemplos</h4>
  <pre><code>placeholder_cond:
  type: PLACEHOLDER
  value: "%player_name%==RaulH22"</code></pre>

  <pre><code>placeholder_cond:
    type: PLACEHOLDER
    value: "%player_food_level%<10"</code></pre>
</details>

<details>
  <summary><h3 id="time">⏳ TIME</h3></summary>
  <p>⚠️ Essa condição só deve ser usada no TRIGGER de tipo TIME_TICK</p>
  <p><b>Descrição:</b> Verifica os parâmetros continuamente por um número de segundos definido no início.</p>
  <p><b>Parâmetros:</b> Iguais ao tipo PLAYER, mas começam com o tempo de checagem em segundos.</p>
  <pre><code>time_condition:
  type: TIME
  value: "10;atWater=true;biome=SNOWY_PLAINS"</code></pre>
</details>


<details>
  <summary><h3 id="damage">🗡️ DAMAGE</h3></summary>
  <p>⚠️ Essa condição só deve ser usada no TRIGGER de tipo ENTITY_DAMAGE</p>
  <p><b>Descrição:</b> Verifica se o jogador possui os <b>parâmetros</b> especificados no momento do contagio.</p>

  <h4>🔤 Parâmetros String</h4>
  <ul>
    <li><b>cause</b>: <a href="https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html">Causa</a> do dano.<br><code>value: cause=ENTITY_ATTACK</code></li>
    <li><b>damager</b>: Aqui pode ser <code>ENTITY</code> ou <code>BLOCK</code>. <br><code>value: damager=ENTITY</code></li>
    <li><b>type</b>: Tipo da <a href="https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html">entidade</a> ou <a href="https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html">bloco</a>, fonte do dano. <br><code>value: type=ZOMBIE</code></li>
    <li><b>name</b>: Nome da entitdade, fonte do dano. <br><code>value: name=Morte</code></li>
  </ul>

  <h4>📏 Parâmetros Numéricos</h4>
  <ul>
    <li><b>damage</b>: Dano recebido. <br><code>value: damage>10</code></li>
    <li><b>final_damage</b>: Dano recebido calculado. <br><code>value: final_damage>=10</code></li>
  </ul>

  <h4>📚 Exemplo completo</h4>
  <pre><code>disease_condition:
  type: DISEASE
  value: "disease=pneumonia; group=lung; time>20s"</code></pre>
</details>