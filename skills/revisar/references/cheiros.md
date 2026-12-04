# Cheiros de código

Base que vale mesmo quando o repositório não documenta nada. Tirada de Fowler, *Refactoring*, cap. 3. Duas regras:

- **O repositório vence.** Se um padrão documentado aceita o que o cheiro marcaria, o cheiro sai.
- **Sempre julgamento.** Cada um é "possível X", nunca violação dura.

Formato: o que é → como resolver.

- **Nome misterioso**: função, variável ou tipo cujo nome não diz o que faz ou guarda. → Renomear; se não sai um nome honesto, o desenho está confuso.
- **Código duplicado**: a mesma forma de lógica em mais de um trecho ou arquivo do diff. → Extrair a forma comum e chamar dos dois lugares.
- **Inveja de dados** (Feature Envy): método que lê mais os dados de outro objeto que os próprios. → Mover o método para junto dos dados.
- **Bando de dados** (Data Clumps): os mesmos campos ou parâmetros viajando sempre juntos. → Juntar num tipo e passar o tipo.
- **Obsessão por primitivo**: string ou número no lugar de um conceito do domínio que merece tipo próprio. → Criar o tipo pequeno.
- **Switch repetido**: o mesmo `if`/`switch` sobre o mesmo tipo em vários lugares. → Polimorfismo, ou um mapa que os dois lugares usam.
- **Cirurgia de espingarda** (Shotgun Surgery): uma mudança lógica obriga edições espalhadas por muitos arquivos. → Reunir o que muda junto num módulo.
- **Mudança divergente**: um arquivo editado por vários motivos sem relação. → Separar para cada módulo mudar por um motivo.
- **Generalidade especulativa**: abstração, parâmetro ou gancho para uma necessidade que a task não tem. → Apagar; voltar ao simples até a necessidade aparecer.
- **Cadeia de mensagens**: `a.b().c().d()` que o chamador não deveria conhecer. → Esconder o caminho atrás de um método no primeiro objeto.
- **Intermediário** (Middle Man): classe ou função que quase só repassa a chamada. → Cortar e chamar o destino direto.
- **Herança recusada**: subclasse que ignora ou sobrescreve quase tudo que herda. → Trocar herança por composição.
