<hr>
<h1 id="creating_disease">🧪 Criando uma Doença</h1>
<p>Esta página explica como configurar uma nova doença do zero, reunindo todos os sistemas disponíveis no plugin: gatilhos, cura, imunidade, efeitos, contágio e progressão.</p>

<p>Cada doença deve ser criada em um arquivo separado na pasta <code>plugins/LyriusDiseases/diseases</code>, com estrutura YAML conforme o exemplo abaixo:</p>

<hr>
<h2 id="structure">📂 Estrutura Base</h2>

<pre><code>%disease_id%:
  name: %nome_da_doenca%
  priority: %numero_inteiro%
  group: %grupo_de_classificacao%</code></pre>

<ul>
  <li><code>name</code>: Nome exibido da doença.</li>
  <li><code>priority</code>: Prioridade da doença para decisões internas (ex: comparar duas doenças do mesmo grupo).</li>
  <li><code>group</code>: Identificador opcional para agrupar doenças similares (usado em placeholders, interações e progressões).</li>
</ul>

<hr>
<h2 id="triggers">⏱️ Gatilhos</h2>
<p>Definem como e quando a doença é ativada, seja por tempo, dano, bioma, etc.</p>
<p>Para mais detalhes, veja a página <a href="https://github.com/RaulH22/LyriusDesies/wiki/triggers">Triggers</a>.</p>

<pre><code>triggers:
  TIME:
    enabled: true
    chance: 100
    conditions:
      grupo1:
        tempo_exposto:
          type: DISEASE
          value: "disease=flu;time>30s"</code></pre>

<hr>
<h2 id="immunity">🛡️ Imunidade</h2>
<p>Condições nas quais o jogador está temporariamente imune à doença (os gatilhos não terão efeito).</p>
<p>Para mais detalhes, veja a página <a href="https://github.com/RaulH22/LyriusDesies/wiki/immunity">Immunity</a>.</p>

<pre><code>immunity:
  conditions:
    criativo:
      em_modo_criativo:
        type: GAMEMODE
        value: "mode=CREATIVE"</code></pre>

<hr>
<h2 id="cure">🍯 Cura</h2>
<p>Define se e como a doença pode ser curada com um item especial, por si mesmo ou em outros jogadores.</p>
<p>Para detalhes, veja a página <a href="https://github.com/RaulH22/LyriusDesies/wiki/cure">Cure</a>.</p>

<pre><code>cure:
  enabled: true
  use:
    self:
      enabled: true
      permission: disease.cure.flu.self
    other:
      enabled: true
      permission: disease.cure.flu.other
  item:
    material: HONEY_BOTTLE
    name: "&cCura da Gripe"
    lore:
      - "&7Remove a doença instantaneamente"
    custommodeldata: 10</code></pre>

<hr>
<h2 id="effects">💀 Efeitos</h2>
<p>Efeitos que serão aplicados no jogador enquanto estiver infectado.</p>
<p>Para a lista completa de tipos e parâmetros, veja a <a href="https://github.com/RaulH22/LyriusDesies/wiki/disease_effects">página de efeitos</a>.</p>

<pre><code>effects:
  febre:
    type: POTION_EFFECT
    value: "effect=SLOW;duration=40;amplifier=1"
  dano_lento:
    type: DAMAGE
    value: "amount=1.0;interval=60;cause=MAGIC"</code></pre>

<hr>
<h2 id="contagion">🧬 Contágio</h2>
<p>Define como a doença pode se espalhar entre jogadores.</p>
<p>Para todos os tipos e exemplos, acesse a <a href="https://github.com/RaulH22/LyriusDesies/wiki/contagion">página de contágio</a>.</p>

<pre><code>contagion:
  near:
    enabled: true
    radius: 3.0
    base_disease: "flu"
    check_obstruction: false
    chance: 15.0
    check_seconds: 5
  interaction:
    enabled: true
    chance: 6.0
    base_disease: "flu"</code></pre>

<hr>
<h2 id="graduation">📈 Progressão (Graduation)</h2>
<p>Permite transformar a doença atual em outra, sob certas condições (ex: evoluir de gripe para pneumonia).</p>
<p>Esta seção será documentada na página <b><code><a href="https://github.com/RaulH22/LyriusDesies/wiki/graduation">Graduation</a></code></b>.</p>

<pre><code>graduation:
  disease: pneumonia
  conditions:
    progressao:
      tempo_exposto:
        type: DISEASE
        value: "disease=flu;time>300s"</code></pre>
