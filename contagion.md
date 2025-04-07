<hr>
<h1 id="contagion">🧬 Contágio</h1>
<p>O sistema de contágio define como doenças se espalham entre jogadores automaticamente.</p>
<p>Você pode configurar múltiplos tipos de contágio para cada doença. Cada um tem suas próprias condições, chances e configurações.</p>
<p>É possível configurar contágios do tipo <code>near</code> (por proximidade), <code>attack</code> (em combate) e <code>interact</code> (em interações).</p>

<p>Todos os modos de contágio seguem a seguinte estrutura base:</p>

<pre><code>contagion:
  &lt;tipo&gt;:
    &lt;subtipo&gt;:
      base_disease: "&lt;id_da_doenca&gt;"
      enabled: &lt;true/false&gt;
      chance: &lt;0-100&gt;
      radius: &lt;raio&gt;            # Apenas para tipo NEAR
      check_seconds: &lt;segundos&gt; # Apenas para tipo NEAR
      conditions:
        &lt;grupo&gt;:
          &lt;nome_da_condicao&gt;:
            type: &lt;TIPO_CONDICAO&gt;
            value: "&lt;valores&gt;"
</code></pre>

<p>Para ver a lista de <a href="https://github.com/RaulH22/LyriusDesies/wiki/conditions/">conditions</a> disponíveis, acesse a documentação correspondente.</p>

<hr>
<h2 id="contagion_types">🦠 Tipos de Contágio</h2>

<details>
<summary><h3 id="contagion_near">📡 NEAR</h3></summary>
<p><b>Descrição:</b> Contamina jogadores próximos de alguém infectado após um tempo e sob certas condições.</p>
<p>Usa verificação a cada <code>check_seconds</code> e tenta infectar qualquer jogador dentro do <code>radius</code> configurado.</p>
<p>É necessário que <code>enabled</code> esteja como <code>true</code>, e as <code>conditions</code> sejam cumpridas (se existirem).</p>

<h4>📚 Exemplo</h4>
<pre><code>contagion:
  near:
    base_disease: "flu"
    enabled: true
    chance: 15.0
    radius: 3.0
    check_seconds: 5
    conditions:
      base:
        tempo_exposto:
          type: DISEASE
          value: "disease=flu;time>10s"</code></pre>
</details>

<details>
<summary><h3 id="contagion_attack">🗡️ ATTACK</h3></summary>
<p><b>Descrição:</b> Permite contágio durante combates, dependendo de quem está infectado.</p>
<ul>
  <li><code>infected_attacker</code>: o atacante está infectado e tenta infectar o alvo.</li>
  <li><code>infected_victim</code>: a vítima está infectada e tenta infectar o atacante.</li>
</ul>

<h4>📚 Exemplo</h4>
<pre><code>contagion:
  attack:
    infected_attacker:
      base_disease: "flu"
      enabled: true
      chance: 10.0
      conditions:
        base:
          tempo_exposto:
            type: DISEASE
            value: "disease=flu;time>10s"
    infected_victim:
      base_disease: "flu"
      enabled: true
      chance: 8.0
      conditions:
        base:
          tempo_exposto:
            type: DISEASE
            value: "disease=flu;time>10s"</code></pre>
</details>

<details>
<summary><h3 id="contagion_interact">🤝 INTERACT</h3></summary>
<p><b>Descrição:</b> Permite contágio ao interagir com outros jogadores, como clicar neles com o botão direito.</p>
<ul>
  <li><code>infected_clicker</code>: o jogador que clicou está infectado e tenta infectar o alvo.</li>
  <li><code>infected_target</code>: o jogador clicado está infectado e tenta infectar quem clicou nele.</li>
</ul>

<h4>📚 Exemplo</h4>
<pre><code>contagion:
  interact:
    infected_clicker:
      base_disease: "flu"
      enabled: true
      chance: 6.0
      conditions:
        base:
          tempo_exposto:
            type: DISEASE
            value: "disease=flu;time>10s"
    infected_target:
      base_disease: "flu"
      enabled: true
      chance: 4.0
      conditions:
        base:
          tempo_exposto:
            type: DISEASE
            value: "disease=flu;time>10s"</code></pre>
</details>
