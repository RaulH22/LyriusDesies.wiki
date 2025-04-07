<html>
	<head>
		<title></title>
	</head>
	<body>
		<!--StartFragment-->
		<hr data-end="75" data-start="72" />
		<h2 data-end="92" data-start="77">
			🧪 Condi&ccedil;&otilde;es</h2>
		<p data-end="260" data-start="94">
			Condi&ccedil;&otilde;es s&atilde;o verifica&ccedil;&otilde;es usadas para definir <strong data-end="153" data-start="141">gatilhos</strong>, <strong data-end="169" data-start="155">imunidades</strong> e <strong data-end="181" data-start="172">curas</strong> em doen&ccedil;as. Elas verificam o estado do jogador e retornam verdadeiro ou falso.</p>
		<p data-end="316" data-start="262">
			Voc&ecirc; pode combin&aacute;-las com <strong data-end="306" data-start="288">sintaxe l&oacute;gica</strong> poderosa.</p>
		<hr data-end="321" data-start="318" />
		<h2 data-end="342" data-start="323">
			📌 Sintaxe Geral</h2>
		<div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary">
			<div class="overflow-y-auto p-4" dir="ltr">
				Padr&atilde;o:&nbsp;<code class="whitespace-pre! language-yaml"><span><span><span class="hljs-string">&lt;tipo&gt;&lt;operador&gt;&lt;valor&gt;</span></span></span></code></div>
			<div class="overflow-y-auto p-4" dir="ltr">
				V&aacute;rias condi&ccedil;&otilde;es podem ser organizadas na estrutura <code>conditons</code>&nbsp;funcionando como (AND) e (OR).</div>
			<div class="overflow-y-auto p-4" dir="ltr">
				&nbsp;</div>
			<div class="overflow-y-auto p-4" dir="ltr">
				`
      conditions:
        damage:
          high_damage:
            type: DAMAGE
            value: cause=ENTITY_ATTACK; damage>=4
				`<br />
				&nbsp;</div>
		</div>
		<hr data-end="541" data-start="538" />
		<h2 data-end="567" data-start="543">
			🧾 Lista de Condi&ccedil;&otilde;es</h2>
		<h3 data-end="592" data-start="569">
			🎯 Atributos Gerais</h3>
		<div class="overflow-x-auto contain-inline-size">
			Condi&ccedil;&atilde;o | Exemplo | Descri&ccedil;&atilde;o -- | -- | -- health | &lt;=10 | Vida atual do jogador food | &gt;=15 | N&iacute;vel de fome level | ==20 | N&iacute;vel de experi&ecirc;ncia fireticks | &gt;0 | Tempo pegando fogo freezeticks | &gt;0 | Tempo congelado sleepticks | &gt;100 | Tempo dormindo arrowsinbody | &gt;3 | Flechas cravadas no corpo</div>
		<hr data-end="3145" data-start="3142" />
		<h2 data-end="3176" data-start="3147">
			🔀 Combina&ccedil;&atilde;o de Condi&ccedil;&otilde;es</h2>
		<pre class="overflow-visible!" data-end="3263" data-start="3178">
</pre>
		<div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary">
			<div class="overflow-y-auto p-4" dir="ltr">
				<code class="whitespace-pre! language-yaml"><span><span><span class="hljs-attr">group_a:</span></span><span> </span><span><span class="hljs-bullet">-</span></span><span> </span><span><span class="hljs-string">hasitem=MILK_BUCKET</span></span><span> </span><span><span class="hljs-bullet">-</span></span><span> </span><span><span class="hljs-string">biome=PLAINS</span></span><span> </span><span><span class="hljs-attr">group_b:</span></span><span> </span><span><span class="hljs-bullet">-</span></span><span> </span><span><span class="hljs-string">health&lt;=4</span></span><span> </span></span></code></div>
		</div>
		<blockquote data-end="3403" data-start="3265">
			<p data-end="3403" data-start="3267">
				✅ Se <strong data-end="3294" data-start="3272">grupo_a OU grupo_b</strong> for verdadeiro, a condi&ccedil;&atilde;o &eacute; satisfeita.<br data-end="3338" data-start="3335" />
				Dentro de cada grupo, todas as condi&ccedil;&otilde;es devem ser verdadeiras.</p>
		</blockquote>
		<hr data-end="3408" data-start="3405" />
		<p data-end="3497" data-start="3410">
			&nbsp;</p>
		<!--EndFragment-->
		<p>
			&nbsp;</p>
	</body>
</html>
