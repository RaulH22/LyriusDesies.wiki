<!--StartFragment--><hr data-start="95" data-end="98" class="">
<h2 id="condicoes">🧪 Condições</h2>
<p>Condições são verificações usadas para definir gatilhos, imunidades e curas em doenças. Elas verificam o estado do jogador e retornam verdadeiro ou falso.</p>
<p>Você pode combiná-las com sintaxe lógica poderosa.</p>

<!--StartFragment--><hr data-start="95" data-end="98" class="">
<h2 id="sintaxe">📌 Sintaxe Geral</h2>
<p>Padrão da condição:</p>
<pre><code>condicao1:
    type: &lt;tipo da condicao&gt;
    value: &lt;parametros&gt;
</code></pre>

<p>Várias condições podem ser organizadas na estrutura <code>conditions</code> funcionando como (E) e (OU).</p>
<pre><code>conditions:
  grupo1:
    condicao1:
      type: DAMAGE
      value: cause=ENTITY_ATTACK; damage>=4
    condicao2:
      type: PERMISSION
      value: "!lyriusdisease.immune.low_fall"
  grupo2:
    condicao1:
      type: DAMAGE
      value: cause=ENTITY_ATTACK; damage>=10
</code></pre>

<!--StartFragment--><hr data-start="95" data-end="98" class="">
<h2 id="operadores">⁉️ Operadores</h2>

<details open>
<summary><strong>✅ Booleanos (true/false)</strong></summary>
<ul>
  <li>= → Verifica se o valor é igual ao outro. Ex: <code>true=true</code></li>
  <li>!= → Verifica se o valor não é igual ao outro. Ex: <code>true!=false</code></li>
</ul>
</details>

<details>
<summary><strong>🧮 Numéricos</strong></summary>
<ul>
  <li>=, !=, &gt;, &gt;=, &lt;, &lt;= → Operadores padrão</li>
  <li>?in(): → Verifica se está na lista. Ex: <code>Peste?in(Peste, Praga, Doenca)</code></li>
  <li>?!in(): → Verifica se não está na lista. Ex: <code>Peste?!in(Peste, Praga, Doenca)</code></li>
</ul>
</details>

<details>
<summary><strong>📃 Strings</strong></summary>
<ul>
  <li>=, != → Comparação não sensitiva</li>
  <li>==, !== → Comparação sensitiva</li>
  <li>?startswith: → Começa com. Ex: <code>Peste?startswith:Pes</code></li>
  <li>?endswith: → Termina com. Ex: <code>Peste?endswith:te</code></li>
  <li>?in(), ?!in() → Mesma lógica dos numéricos</li>
  <li>~ → Regex. Ex: <code>Peste123~Peste\d+</code></li>
  <li>!~ → Regex negativa. Ex: <code>Peste123!~Peste\d+</code></li>
</ul>
</details>

<!--StartFragment--><hr data-start="95" data-end="98" class="">
<h2 id="tipos-condicao">🎯 Tipos de Condição</h2>
<p><strong>Parâmetros múltiplos são separados por ponto e vírgula (<code>;</code>).</strong></p>

<details open>
<summary><h3 id="permission">🪪 PERMISSION</h3=3></summary>
<p><b>Descrição:</b> Verifica se o jogador possui a permissão do <code>value</code>.</p>
<p><b>Parâmetros:</b> <code>!</code> opcional no começo do <code>value</code> para inverter.</p>
<pre><code>permission_condition:
    type: PERMISSION
    value: "lyriusdisease.immune.all"
</code></pre>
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
  <li><b>fireticks</b>: Tempo em ticks que o jogador está pegando fogo.<br>
    <code>value: fireticks>20</code>
  </li>
  <li><b>freezeticks</b>: Tempo que o jogador está congelado.<br>
    <code>value: freezeticks>=10</code>
  </li>
  <li><b>height</b>: Altura Y do jogador.<br>
    <code>value: height>=70</code>
  </li>
  <li><b>food</b>: Nível de fome do jogador (0–20).<br>
    <code>value: food<=6</code>
  </li>
  <li><b>level</b>: Nível de experiência do jogador.<br>
    <code>value: level>=30</code>
  </li>
  <li><b>sleepticks</b>: Tempo que o jogador está dormindo.<br>
    <code>value: sleepticks>60</code>
  </li>
  <li><b>light</b>: Nível de luz no local onde o jogador está (0–15).<br>
    <code>value: light<5</code>
  </li>
  <li><b>arrowsinbody</b>: Número de flechas presas no jogador.<br>
    <code>value: arrowsinbody>=3</code>
  </li>
</ul>

<h4>🔤 Parâmetros String</h4>
<ul>
  <li><b>world</b>: Nome do mundo.<br>
    <code>value: world=world</code>
  </li>
  <li><b>biome</b>: Bioma atual do jogador.<br>
    <code>value: biome=in(SNOWY_PLAINS,TAIGA)</code>
  </li>
  <li><b>weather</b>: Clima atual. Pode ser <code>clear</code>, <code>rain</code> ou <code>storm</code>.<br>
    <code>value: weather=rain</code>
  </li>
  <li><b>haspotioneffect</b>: Nome do efeito de poção ativo. Suporta regex.<br>
    <code>value: haspotioneffect~.*speed.*</code>
  </li>
</ul>

<h4>🔘 Parâmetros Booleanos</h4>
<ul>
  <li><b>atwater</b>: Verifica se o jogador está em contato com água.<br>
    <code>value: atwater=true</code>
  </li>
</ul>

<h4>🛠️ Parâmetros Customizados</h4>
<ul>
  <li><b>equipment</b>: Verifica se o jogador está vestindo determinado item (por material).<br>
    <code>value: equipment=DIAMOND_CHESTPLATE</code>
  </li>
  <li><b>hasitem</b>: Verifica se o jogador possui um item específico, com NBT opcional.<br>
    <code>value: hasitem=DIAMOND{display:{Name:'"§bEspada Suprema"'}};</code>
  </li>
  <li><b>hasitemcategory</b>: Verifica se o jogador possui um item listado numa categoria definida em <code>config.yml</code>.<br>
    <code>value: hasitemcategory=swords</code>
  </li>
  <li><b>scoreboard</b>: Verifica o valor de um objetivo no scoreboard.<br>
    <code>value: scoreboard=kills:>=10</code>
  </li>
</ul>

<h4>📚 Exemplo completo</h4>
<pre><code>damage_condition:
  type: PLAYER
  value: "fireticks>20;freezeticks>=10;height>=70;atwater=true;world=world;biome=in(SNOWY_PLAINS,TAIGA);weather=rain;haspotioneffect~.*speed.*;arrowsinbody>=3;equipment=DIAMOND_CHESTPLATE;food<=6;level>=30;sleepticks>60;scoreboard=kills:>=10;light<5;hasitem=DIAMOND{display:{Name:'\"§bEspada Suprema\"'}};hasitemcategory=swords"
</code></pre>
</details>

<details>
<summary><h3 id="time">⏳ TIME</h3></summary>
<p>⚠️ Essa condição só deve ser usada no TRIGGER de tipo TIME_TICK</p>
<p><b>Descrição:</b> Verifica os parâmetros continuamente por um número de segundos definido no início.</p>
<p><b>Parâmetros:</b> Iguais ao tipo PLAYER, mas começam com o tempo de checagem em segundos.</p>
<pre><code>time_condition:
    type: TIME
    value: "10;atWater=true;biome=SNOWY_PLAINS"
</code></pre>
</details>

<details>
<summary><h3 id="damage">🗡️ DAMAGE</h3></summary>

<p><b>Descrição:</b> Verifica se o jogador recebeu dano com determinadas características, como tipo de entidade atacante, valor do dano, causa, arma usada e mais.</p>

<p><b>Parâmetros disponíveis:</b></p>

<ul>
  <li><b>⚠️ cause</b>: Tipo de dano. Deve ser um valor do enum <code>DamageCause</code> (ex: <code>FIRE</code>, <code>ENTITY_ATTACK</code>, <code>MAGIC</code>).<br>
    <code>value: cause=FIRE</code>
  </li>
  <li><b>📉 damage</b>: Valor do dano bruto (antes de armadura e resistência). Suporta operadores (<code>&gt;=</code>, <code>&lt;</code>, <code>!=</code>, etc).<br>
    <code>value: damage>=4</code>
  </li>
  <li><b>💥 final_damage</b>: Valor final do dano após defesas.<br>
    <code>value: final_damage<2</code>
  </li>
  <li><b>👤 damager</b>: Tipo da entidade que causou o dano (ex: <code>PLAYER</code>, <code>ZOMBIE</code>).<br>
    <code>value: damager=PLAYER</code>
  </li>
  <li><b>🧟 type</b>: Tipo de entidade que recebeu o dano. Útil para configurar condições de dano que afetam outros mobs além do jogador.<br>
    <code>value: type=PLAYER</code>
  </li>
  <li><b>🏷️ name</b>: Nome da entidade atacante. Pode ser útil para identificar entidades com nomes personalizados.<br>
    <code>value: name=WitherBoss</code>
  </li>
  <li><b>🧪 chance</b>: Chance de a condição ser verdadeira, mesmo que todos os parâmetros coincidam (valor entre 0.0 e 1.0).<br>
    <code>value: chance=0.25</code>
  </li>
  <li><b>🗝️ keys</b>: Lista de <code>NamespacedKey</code> exigidas na entidade atacante, no formato <code>(key1,key2,...)</code>.<br>
    <code>value: keys=(myplugin:infected,myplugin:marked)</code>
  </li>
  <li><b>🛡️ weapon</b>: Arma usada pelo atacante. Pode conter NBT opcional.<br>
    <code>value: weapon=IRON_SWORD{display:{Name:'"§fEspada de Prata"'}};</code>
  </li>
  <li><b>📂 weapon_category</b>: Categoria de item usada como arma, definida em <code>config.yml</code> no campo <code>Placeholders.items</code>.<br>
    <code>value: weapon_category=swords</code>
  </li>
</ul>

<h4>📚 Exemplo completo</h4>
<pre><code>damage_condition:
  type: DAMAGE
  value: "cause=FIRE;damage>=5;final_damage<3;damager=ZOMBIE;type=PLAYER;name=Infected;chance=0.5;keys=(myplugin:infected);weapon_category=swords;weapon=IRON_SWORD{display:{Name:'\"§fEspada de Prata\"'}};"
</code></pre>
</details>

<details>
<summary><h3 id="disease">🦠 DISEASE</h3></summary>

<p><b>Descrição:</b> Verifica se o jogador possui uma doença específica (ou grupo de doenças), com determinado nível e tempo de infecção. Pode ser usado para condicionar efeitos ou contágios com base no histórico atual de infecções do jogador.</p>

<p><b>Parâmetros disponíveis:</b></p>

<ul>
  <li><b>🔤 Strings:</b> Correspondência com ID da doença ou grupo, aceitando regex.</li>
  <li><b>📏 Numéricos:</b> Comparações com nível da doença ou tempo de infecção.</li>
</ul>

<hr>

<h4>🔤 Parâmetros String</h4>
<ul>
  <li><b>disease</b>: ID da doença que o jogador deve ter. Suporta regex.<br>
    <code>value: disease~flu_.*</code>
  </li>
  <li><b>group</b>: Grupo da doença (definido no YAML de cada doença). Suporta regex.<br>
    <code>value: group=undead</code>
  </li>
</ul>

<h4>📏 Parâmetros Numéricos</h4>
<ul>
  <li><b>level</b>: Nível da doença no jogador.<br>
    <code>value: level>=2</code>
  </li>
  <li><b>time</b>: Tempo desde o início da infecção. Aceita segundos (s), minutos (m), horas (h) ou dias (d).<br>
    <code>value: time>=5m</code>
  </li>
</ul>

<h4>📚 Exemplo completo</h4>
<pre><code>disease_condition:
  type: DISEASE
  value: "disease~flu_.*;group=undead;level>=2;time>=5m"
</code></pre>
</details>

<details>
<summary><h3 id="placeholder">✏️ PLACEHOLDER</h3></summary>

<p><b>Descrição:</b> Verifica o valor de um <code>placeholder</code> da PlaceholderAPI para o jogador e compara com um valor esperado. Pode ser usado para condicionar efeitos com base em dados dinâmicos como mana, raça, clima, tempo, região, etc.</p>

<p><b>Parâmetros disponíveis:</b></p>

<ul>
  <li>🧩 <b>placeholder</b>: String com o nome do placeholder (ex: <code>%mana_current%</code>).</li>
  <li>⚖️ <b>operador</b>: Qualquer operador compatível com <code>NumberMatcher</code> ou <code>StringMatcher</code> (ex: <code>=</code>, <code>!=</code>, <code>~</code>, <code>in(...)</code>, <code>>=</code>, etc).</li>
  <li>🔤 <b>valor</b>: Valor a ser comparado com o resultado do placeholder. Pode ser numérico ou texto.</li>
</ul>

<p><b>Formato:</b></p>
<p><code>[placeholder][operador][valor]</code></p>

<h4>📚 Exemplos</h4>
<pre><code>placeholder_condition:
  type: PLACEHOLDER
  value: "%mana_current%>=50"
</code></pre>

<pre><code>placeholder_condition:
  type: PLACEHOLDER
  value: "%race_player%=orc"
</code></pre>

<pre><code>placeholder_condition:
  type: PLACEHOLDER
  value: "%worldguard_region_name%~infected_zone_.*"
</code></pre>
</details>

