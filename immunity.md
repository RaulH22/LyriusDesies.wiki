<hr>
<h1 id="immunity">🛡️ Imunidade</h1>
<p>O sistema de imunidade define condições nas quais o jogador está imune a uma doença, ou seja, os gatilhos (triggers) da doença não terão efeito enquanto as condições forem verdadeiras.</p>
<p>Isso permite configurar situações como "jogadores em modo criativo não pegam doenças" ou "jogadores com certo item estão protegidos".</p>

<p>A imunidade não remove a doença do jogador, mas impede que ela progrida ou que seus efeitos/gatilhos sejam aplicados.</p>

<hr>
<h2 id="immunity_config">⚙️ Estrutura da Configuração</h2>

<pre><code>immunity:
  conditions:
    &lt;grupo_id&gt;:
      &lt;condicao_id&gt;:
        type: &lt;TIPO_CONDICAO&gt;
        value: "&lt;valores&gt;"</code></pre>

<ul>
  <li>O sistema utiliza a mesma estrutura de condições usada em outras partes do plugin.</li>
  <li>Os grupos funcionam com lógica <b>OR</b>: se qualquer grupo for verdadeiro, a imunidade será aplicada.</li>
  <li>As condições dentro de um grupo funcionam com lógica <b>AND</b>: todas devem ser verdadeiras para o grupo ser considerado válido.</li>
</ul>

<p>Para a lista completa de tipos de condição disponíveis, consulte a <a href="https://github.com/RaulH22/LyriusDesies/wiki/conditions/">documentação de conditions</a>.</p>

<hr>
<h2 id="immunity_example">📚 Exemplo</h2>

<pre><code>immunity:
  conditions:
    modo_criativo:
      tipo_de_jogo:
        type: GAMEMODE
        value: "mode=CREATIVE"
    segurando_item:
      tem_espada_sagrada:
        type: HASITEM
        value: "item=DIAMOND_SWORD{name:Sacred Blade}"</code></pre>

<p>No exemplo acima, a imunidade será aplicada se o jogador estiver em modo criativo <b>ou</b> estiver segurando uma espada com o nome <code>Sacred Blade</code>.</p>
