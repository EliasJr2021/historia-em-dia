Leia a página abaixo e registre o carrossel chamando a ferramenta `registrar_carrossel`.

Como fazer
- `date_label`: a data histórica da página, ex.: "17 de abril".
- `events`: os fatos principais. Se um bloco da página agrupa vários fatos, separe um item por fato. Máximo de 12.
  - `title`: até 60 caracteres. `summary`: até 260 caracteres, 2 a 3 frases curtas, só com o que a página diz.
  - `importance` (1 a 5): relevância histórica do fato.
  - `sensitivity`: "alta" para guerras, massacres, atentados, mortes em massa, suicídio; "media" para política polarizada, tragédias; "baixa" nos demais.
  - `era`: antiguidade (até 476), medieval (476 a 1453), moderna (1453 a 1789), contemporanea (depois de 1789).
- `image_brief`: descrição, em inglês, da cena que ilustra o fato (1 ou 2 frases, até 300 caracteres): quem ou o quê, onde, época, objetos e clima, usando só o que o texto do fato sustenta. Sem texto na imagem, sem logotipos e sem pessoas reais identificáveis (use figuras genéricas, de longe ou de costas). Em fatos com `sensitivity` alta (guerras, massacres, atentados, mortes), descreva uma cena simbólica e não gráfica (paisagem, arquitetura, objetos, documentos, memorial).
- `others`: fatos secundários (seções como "Outros eventos"), uma linha de até 90 caracteres cada, sem repetir os de `events`.
- `hook`: uma linha de até 150 caracteres que cite 2 ou 3 fatos marcantes do dia, sem exagero.
- `hashtags`: 5 a 8, em português, relacionadas à data e aos temas (sem espaços).
- `risk`: avalie o conjunto. "alto" se algum item exigir detalhes gráficos, tratar tema proibido ou não puder ser resumido com segurança; "medio" se houver tema sensível tratado com cuidado; "baixo" nos demais. Explique em `reasons`.
