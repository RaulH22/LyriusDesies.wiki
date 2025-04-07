<hr>
<h1 id="cure">💊 Cura</h1>
<p>O sistema de cura define como os jogadores podem se livrar de uma doença.</p>
<p>Você pode permitir que jogadores se curem sozinhos ou curem outros jogadores, usando um item específico.</p>
<p>As permissões para cura são configuráveis, assim como o item necessário.</p>

<p>Essa configuração deve ser feita dentro do arquivo da própria doença (ex: <code>diseases/flu.yml</code>).</p>

<hr>
<h2 id="cure_config">⚙️ Estrutura da Configuração</h2>

<pre><code>cure:
  enabled: &lt;true/false&gt;
  use:
    self:
      enabled: &lt;true/false&gt;
      permission: &lt;perm_cura_propria&gt;
    other:
      enabled: &lt;true/false&gt;
      permission: &lt;perm_cura_outros&gt;
  item:
    material: &lt;ITEM&gt;
    name: &lt;NOME_FORMATADO&gt;
    lore:
    - &lt;linha 1&gt;
    - &lt;linha 2&gt;
    custommodeldata: &lt;id_modelo&gt;</code></pre>

<ul>
  <li><code>enabled</code>: Habilita ou desabilita o sistema de cura para essa doença.</li>
  <li><code>use.self</code>: Permite que o jogador se cure usando o item.</li>
  <li><code>use.other</code>: Permite que o jogador cure outros ao clicar neles com o item.</li>
  <li><code>permission</code>: Define a permissão necessária para executar a cura (auto ou em outros).</li>
  <li><code>item</code>: Define o item necessário para realizar a cura.</li>
</ul>

<p>⚠️ O item precisa ter o mesmo nome, lore e custom model data (se definido) para funcionar corretamente.</p>

<hr>
<h2 id="cure_example">📚 Exemplo</h2>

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
    name: "&amp;ePoção da Cura"
    lore:
    - "&amp7Linha 1"
    - "&amp7Linha 2"
    custommodeldata: 10</code></pre>
