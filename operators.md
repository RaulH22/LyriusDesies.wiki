
<!--StartFragment--><hr data-start="95" data-end="98" class="">
<h2 id="operadores">⁉️ Operadores</h2>

<summary><strong>✅ Booleanos (true/false)</strong></summary>
<ul>
  <li>= → Verifica se o valor é igual ao outro. Ex: <code>true=true</code></li>
  <li>!= → Verifica se o valor não é igual ao outro. Ex: <code>true!=false</code></li>
</ul>

<summary><strong>🧮 Numéricos</strong></summary>
<ul>
  <li>=, !=, &gt;, &gt;=, &lt;, &lt;= → Operadores padrão</li>
  <li>?in(): → Verifica se está na lista. Ex: <code>Peste?in(Peste, Praga, Doenca)</code></li>
  <li>?!in(): → Verifica se não está na lista. Ex: <code>Peste?!in(Peste, Praga, Doenca)</code></li>
</ul>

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
