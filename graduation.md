<hr>
<h1 id="graduation">📈 Graduation (Progressão de Doença)</h1>
<p>O sistema de <b>graduation</b> permite que uma doença evolua automaticamente para outra com base em condições específicas. Isso é útil para simular doenças com estágios, como uma gripe que pode se tornar pneumonia se não for tratada.</p>

<hr>
<h2 id="estrutura">📂 Estrutura</h2>

<p>A seção <code>graduation</code> deve ser definida dentro do arquivo da doença original.</p>

<pre><code>
  graduation:
    disease: pneumonia
    conditions:
      agravamento:
        continua_exposto:
          type: TIME
          value: "300;atWater=true;biome=SNOWY_PLAINS"</code></pre>

<ul>
  <li><code>disease</code>: ID da doença para a qual o jogador será promovido.</li>
  <li><code>conditions</code>: Condições que devem ser verdadeiras para que a progressão aconteça (mesmo sistema de <a href="https://github.com/RaulH22/LyriusDesies/wiki/conditions">conditions</a> e <a href="https://github.com/RaulH22/LyriusDesies/wiki/triggers">triggers</a>).</li>
</ul>

<p>A verificação dessas condições é feita periodicamente enquanto o jogador estiver infectado com a doença original.</p>

<hr>
<h2 id="exemplo">📌 Exemplo Completo</h2>

<pre><code>flu:
  name: "&bGripe"
  priority: 1
  group: viral
  graduation:
    disease: pneumonia
    conditions:
      agravamento:
        continua_exposto:
          type: TIME
          value: "300;atWater=true;biome=SNOWY_PLAINS"</code></pre>

<p>No exemplo acima, a doença <code>flu</code> será substituída por <code>pneumonia</code> ficar pelo menos 15 segundos dentro da agua em uma tundra nevada.</p>

<hr>
<h2 id="notas">📝 Notas Importantes</h2>

<ul>
  <li>As doenças devem estar corretamente registradas nos arquivos individuais dentro da pasta <code>diseases</code>.</li>
  <li>Condições são avaliadas em grupos com lógica <b>AND</b> dentro do grupo e <b>OR</b> entre grupos.</li>
  <li>Assim que uma progressão ocorre, a doença original é curada e a nova é aplicada.</li>
</ul>
