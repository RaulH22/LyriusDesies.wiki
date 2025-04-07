# =>>>>>>>>>>>>> EDITAR
🔒 Imunidades & Curas
O sistema permite definir quem é imune a uma doença e como ela pode ser curada, com base em condições personalizadas.

🛡 Imunidades
A seção immunity define grupos de condições que impedem o jogador de ser infectado ou de sofrer efeitos da doença.

yaml
Copiar
Editar
immunity:
  natural_immunity:
    - hasitem=TOTEM_OF_UNDYING
  fire_resistance:
    - potion=FIRE_RESISTANCE
🧠 Lógica
Dentro de cada grupo (ex: natural_immunity), todas as condições devem ser verdadeiras (lógica AND).

Basta que um grupo seja satisfeito para o jogador ser considerado imune (lógica OR entre grupos).

💊 Cura
A seção cure funciona exatamente como a de imunidade, mas representa condições para curar a doença automaticamente.

yaml
Copiar
Editar
cure:
  drink_milk:
    - hasitem=MILK_BUCKET
  low_health:
    - health<=4
💡 Ao ser curado, o jogador é removido da doença, e seus efeitos cessam imediatamente.

✅ Condições Suportadas
As mesmas condições usadas em triggers, como:

hasitem

health

potion

biome

equipment

fireticks

damage (em triggers apenas)

E outras...

Veja 🧪 Condições para a lista completa e sintaxes detalhadas.

🧪 Exemplo Completo
yaml
Copiar
Editar
immunity:
  divine_protection:
    - hasitem=%holy_amulet%

cure:
  milk_cure:
    - hasitem=MILK_BUCKET
