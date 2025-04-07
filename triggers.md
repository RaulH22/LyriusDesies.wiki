# =>>>>>>>>>>>>> EDITAR
<html>
<body>
<!--StartFragment--><hr data-start="85" data-end="88" class="">
<h2 data-start="90" data-end="116" class="">⚙️ Gatilhos e Condições</h2>
<p data-start="118" data-end="262" class="">Os <strong data-start="121" data-end="133">gatilhos</strong> determinam quando uma doença será contraída. Cada gatilho pode conter <strong data-start="204" data-end="227">grupos de condições</strong> configuráveis com lógica avançada.</p>
<hr data-start="264" data-end="267" class="">
<h3 data-start="269" data-end="295" class="">🧠 Lógica de Avaliação</h3>
<ul data-start="297" data-end="428">
<li data-start="297" data-end="349" class="">
<p data-start="299" data-end="349" class=""><strong data-start="299" data-end="305">OR</strong> entre grupos de condições (chaves do YAML).</p>
</li>
<li data-start="350" data-end="428" class="">
<p data-start="352" data-end="428" class=""><strong data-start="352" data-end="359">AND</strong> dentro de cada grupo (múltiplas condições precisam ser verdadeiras).</p>
</li>
</ul>
<p data-start="430" data-end="438" class="">Exemplo:</p>
<pre class="overflow-visible!" data-start="440" data-end="573"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">yaml</div><div class="sticky top-9"><div class="absolute right-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copiar"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copiar</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Editar</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yaml"><span><span><span class="hljs-attr">triggers:</span></span><span>
  </span><span><span class="hljs-attr">grupo1:</span></span><span>
    </span><span><span class="hljs-attr">type:</span></span><span> </span><span><span class="hljs-string">TIME</span></span><span>
    </span><span><span class="hljs-attr">value:</span></span><span> </span><span><span class="hljs-string">duration&gt;=120;biome=DESERT</span></span><span>
  </span><span><span class="hljs-attr">grupo2:</span></span><span>
    </span><span><span class="hljs-attr">type:</span></span><span> </span><span><span class="hljs-string">DAMAGE</span></span><span>
    </span><span><span class="hljs-attr">value:</span></span><span> </span><span><span class="hljs-string">cause=FIRE</span></span><span>
</span></span></code></div></div></pre>
<p data-start="575" data-end="653" class="">Neste caso, o jogador será infectado <strong data-start="612" data-end="652">se grupo1 <em data-start="624" data-end="628">ou</em> grupo2 for verdadeiro</strong>.</p>
<hr data-start="655" data-end="658" class="">
<h3 data-start="660" data-end="683" class="">⏱ Tipos de Gatilhos</h3>
<div class="overflow-x-auto contain-inline-size">
Tipo | Descrição
-- | --
TIME | Condições que se mantêm verdadeiras por um período contínuo (ex: 120 segundos).
DAMAGE | Checa eventos de dano recebidos ou causados pelo jogador.
CONTAGION | Contágio por interação ou proximidade com jogadores infectados.

</div>
<hr data-start="3998" data-end="4001" class="">
<h2 data-start="4003" data-end="4028" class="">🧩 Formato dos Valores</h2>
<ul data-start="4030" data-end="4261">
<li data-start="4030" data-end="4107" class="">
<p data-start="4032" data-end="4107" class=""><strong data-start="4032" data-end="4043">Strings</strong>: podem ser diretas (<code data-start="4064" data-end="4072">DESERT</code>) ou placeholders (<code data-start="4091" data-end="4106">%item_custom%</code>)</p>
</li>
<li data-start="4108" data-end="4172" class="">
<p data-start="4110" data-end="4172" class=""><strong data-start="4110" data-end="4121">Números</strong>: suportam operadores (<code data-start="4144" data-end="4148">&gt;=</code>, <code data-start="4150" data-end="4154">==</code>, <code data-start="4156" data-end="4165">in(...)</code>, <code data-start="4167" data-end="4171">!=</code>)</p>
</li>
<li data-start="4173" data-end="4261" class="">
<p data-start="4175" data-end="4261" class=""><strong data-start="4175" data-end="4184">Itens</strong>: suportam materiais simples (<code data-start="4214" data-end="4221">STONE</code>) ou com NBT (<code data-start="4235" data-end="4260">DIAMOND{Unbreakable:1b}</code>)</p>
</li>
</ul>
<hr data-start="4263" data-end="4266" class="">
<p data-start="4268" data-end="4310" class=""></p><!--EndFragment-->
</body>
</html>